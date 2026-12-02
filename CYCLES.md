Cycles 

-Cycle 1 - Fixing (src/solutions.rs) file code bugs 
    - The budget of the CPU was overflowing, so we kept the budget at 100-unit limit or less so it wont overflow.
    - Fixed the 1 worker holding up the rx.lock() from running to t.run(), workers 2 to 8 were stuck in line behind unable to grab a job, waiting for worker 1 to finish. Therefore by putting rx.lock in its own curly brackets {} it freed the other workers to freely move aroudn and grab jobs to work on all at the same time.
    - No more jobs arriving being z, and e when it waiting in an empty queue, it goes from e && to z. which explains should_stop(-c: &Counters, e: bool, z: bool). In other words where it says should_stop, in e, the queue is empty, therefore z means no more jobs. When ther no jobs it quits in the middle, which then inserts e && z in the empty part to continue the proces of the queue to make sure the line is empty to complete a total finish. 
    -  

