Cycles 

-Cycle 1 - Fixing (src/solutions.rs) file code bugs 
    - The budget of the CPU was overflowing, so we kept the budget at 100-unit limit or less so it wont overflow.
    - Fixed the 1 worker holding up the rx.lock() from running to t.run(), workers 2 to 8 were stuck in line behind unable to grab a job, waiting for worker 1 to finish. Therefore by putting rx.lock in its own curly brackets {} it freed the other workers to freely move aroudn and grab jobs to work on all at the same time.
    - No more jobs arriving being z, and e when it waiting in an empty queue, it goes from e && to z. which explains should_stop(-c: &Counters, e: bool, z: bool). In other words where it says should_stop, in e, the queue is empty, therefore z means no more jobs. When ther no jobs it quits in the middle, which then inserts e && z in the empty part to continue the proces of the queue to make sure the line is empty to complete a total finish. 
    -  Instead of using FIFO front() and pop_front() where the first one in, and first one out, which has a strick program of doing one by one, got changed to using with ( filter + min_by_key), where it scans the whole queue and chooses the best job to execute and do. 
    - After finising the src/resolutions.rs cargo --test-alltargets was executed and all the 17 origianl test ran and passed. 

-Cycle 2 Adjusting (src/test.rs) 
    -Baseline and most of the test where left untouched with the only exception of adding 5 more test to stress test the code for bugs, after burst. 
    -Originally there was 17 tests to check the uniformality of the starter code, the tests where to light to break the code where it intentially hid the bug with 8 workers and only able to do 10-CPU jobs, 5 more tests were added after burst. To catch the load breaking in order to catch the bugs and fix them with a new packing rule. 
    -Test #1 - The starter code started with light cpu burst of 10-cost jobs which never went over the 100 CPU limit with the 8 workers it had, so with this new test 1 it throws a burst of 35-cost instead at t = 0 to proveing that on_dispatch can fix catches it and holds extra jobs back. 
    -Test #2 - In the original code only 1 worker would run the code at time which took forever making the baseline faster than the fixed version. In this case instead of sending 1 worker at a time, in Test #2 all 8 workers were ran at the same time in parrallel, which is much faster. 
    -Test #3 - In the original started code, the burst did all 50 jobs at t = 0, and the queue at the end never emptied until the end. For test 3, 5 short jobs were added to create a quite pause of 60 ms, to the queue temporarly empting it. Proving the e && z fixed the problem of by keeping the job alive and not closing it instead of quiting. 
    -Test #4 - In this test small Io jobs that consume 10 CPU are lined up behind the 35 CPU cost, are used when the CPU budget is closed to being used the 35 CPU cant be used, the small jobs skips ahead using Policy::pop to the finsih the shole batch faster than baseline. 
    -Test #5 - The last test, the queue gets flooded with Io 10 cost of jobs and a few 35 CPU cost to prove the packing rule still has enough budget, for the heavy usage of the CPU to finisht the task cleanly and not finishing it broken. 

-Cycle 3 Fine tunnig Policy::pop to beat Baseline in (src/solutions.rs)
    -The goal for this cycle was to beat baseline by realeasing 1,000-job benchmark with cargo test --release compare_solution_with_baseline -- --ignored --nocapture
    - Took me about 5 trail and error to get the code to be faster than baseline
    - 1. With the first one, In the 1,000 job backlog, it was taking way longet than the 250ms, so the anti-starvation timer would get triggered making the queue go back to the FIFO making the execution slower, by throwing the shortest jobs last and the long ones first which was taking the code forever, making baseline the winner. 
    -2. Second try, the approch for this try was throwing the bigger CPU load first which burned through most of the jobs early, leaving only the 10-cost Io jobs at the end. Which would leave the budget of 20 CPU be wasted becasue there was no workers at the end to use. 
    -3. Third try, was the same problem as the try 2 but backwards, instead of starting of with the big CPU load, started off with the 10 Io cost, which left nothing for the heavy CPU jobs 35 cost to be used, being left to waste. 
    -4. Fourth try, a 30/70 approach was took to use rougly 30 percent of the Io usage of CPU and 70 percent of the CPU usage of 35 cost, but ended up slower than baseline becuase the Io jobs filled up all the 8 workers available trapping the CPU jobs outside to waste. 
    -5. Fifth and final try, the code finally beat baseline by combining balanceing packing and long job first ordering. Instead of letting one job drain everything or use all 8 workers, Policy::pop was used to to preserve the queue ratio, by doing the slowest job first and letting the fast jobs to go after finishing faster. 
    
-Resulsts : After adding 5 extra test, Baseline was defeted by a 9% margin of 36.963 seconds to 40.638 seconds, maknig the code Victory!


Friend 1 - Mario Vergada - 

For src/solution we both fixed the same three thigns of the egine bugs, were our engien therads stay in the safe zone within the 100 CPU usuage. The only difference I could see thats diffrent is the Policy::pop, where in Mario's code he uses the biggest job first where it fits in the 35 CPU first, which uses half of the consumption of the run. Then it uses the 10 Io low consumption jobs at the end where all the 8 workers cap out at 80 CPU usage, and the last 20 of the CPU budget gets wasted. In my code, my Policy::pop my CPU and Io jobs are based on queue ratio, so it uses 2 35 CPU usage compsumption and 3 10 Io to do a complete 100 percent usuage of every CPU ususage, and once in a while use a one CPU usage and 6 Io 10 usage to use 95% of the CPU usage to finish. 

For src/tests the onlly difference I see is that Mario added 3 extra tests for src/tests.rs and I added 5. The concurrency of the Mario checks only two of its workers that overlap in comparison to mine where all 8 workers actually run at the same time. 



Friend 2 - Dayanne Ramos - 

For src/solution just like friend 1 we all fixed the same three engine bugs from solutions,on_dispatch, should_stop, and rx inside run_worker but friend 2 what she did was splitting the CPU usuage and Io into two seperate queues, where the jobs form Io could backfill behind the job of CPU. Also the differnt key from friend was is in Policy::pop always checks the CPU before Io when the CPU has a free budget of 35, which uses the most at the beggining that burns half of the CPU usage and leaves Io at the tail to be used next. Dayanne sticked to FIFO instead of using queue, where the long jobs at the end which end up strugglin to keep up. As for my policy::pop I stick to the ratio queue that I explained in friend 1 with Mario. 

For src/test Dayanna only added 2 test in comparison to me I added 5. The parallel test of Dayanna src/test only runs 4 workers at once, where mine runs 8 jobs with 8 workers at the same time. While my src/test uses a mix of 35 CPU and 10 Io burst while Dayanna's staggers at 60-CPU usuage. 