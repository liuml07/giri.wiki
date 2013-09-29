1. Make Giri code runnable at other platforms besides Linux, e.g. Mac OS X, Cygwin, and FreeBSD.
2. Improve the performance of locking mechanism at the `runtime`
3. Add `tool/Tracer.cpp` to the make list
    * It was removed when upgrading to LLVM 3.4
4. Pass all the test programs of the `test/` directory
5. Try large test cases like _nginx_, _squid_, etc
6. Consider more special function calls in `TracingNoGiri::visitSpecialCall()` function of the tracing pass
7. Write more unit tests with complicated direct/indirect recursive function calls.
8. Double check the \texttt{TraceFile.cpp} to make sure the thread id be checked correctly
9. Parallelize the code writing the entry cache to trace file and adding entry to the cache.