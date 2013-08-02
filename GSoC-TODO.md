As far as improvements to the dynamic slicing Giri code, John T. suggests:

1. Adding support to correctly handle asynchronous events (e.g., signal handlers).
2. Updating the code to LLVM mainline and putting it into the giri SVN repository
3. Reducing the trace size.  Giri currently records the execution of each basic block, load and store, call, and return instruction.  There are things you can do to make the trace smaller (e.g., creating one trace record for control-equivalent basic blocks).
4. Making the giri run-time library thread safe and the slicing thread/process aware.  Right now, I think the events of all processes and threads get thrown together in one trace file.  Each should have a separate trace file, or trace records should indicate which thread is performing a particular operation.
5. Improving the giri run-time.  The current run-time library maps a portion of the trace file into memory, writes trace records into it, and then synchronously munmaps it and then maps in the next portion of the trace file.  This design ensures that we don't swamp memory (the application can produce trace records faster than the OS can write them to disk), but it doesn't overlap computation with I/O very well.  The run-time also has a static size for how many trace records to hold in memory before flushing to disk; this value should be computed dynamically.

In short, I think you would need to:

* Make Giri up to date with LLVM and make it robust.
* Profile it to see where to improve performance
* Make improvements that improve performance or reduce trace size

By John T.