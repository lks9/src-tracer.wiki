The instrumentation consists of macros added to the source code.
Each text trace element consists of one capital letter + an optional hex `num` in lower case.
Size denotes the size of the binary trace format representation (bit padding not included).
Some macros are not added by default, you would need the flag as indicated for `instrumenter.py` (note that `--switch-number` disables `_SWITCH_START()` and `_CASE()` instrumentation).

| Macro                | Text Trace  | Size     | Explanation                                             | `instrumenter.py` |
|----------------------|-------------|----------|---------------------------------------------------------|-------------------|
| `_FUNC(num)`         | `C` + `num` | ≈3 bytes | Function call, use `num` to distinguish functions       |                   |
| `_FUNC_RETURN`       | `R`         | 1 byte   | Function return                                         | `--returns`       |
| `_FUNC_RETURN_TAIL`  | `S`         | 1 byte   | Function return recorded before tail call               | `--returns`       |
| `_SWITCH(num)`       | `D` + `num` | 1-8 byes | case indicated with `num` in a switch-clause            | `--switch-number` |
| `_SWITCH_START(id,cnt)` |          | 0        | Before switch (`id` unique), total cases $\le 2^{cnt}$  |                   |
| `_CASE(i, id, cnt)`  | {`O`,`I`} $^{cnt}$| $cnt$ bits | Case `i` of a switch `id`, with $0 \le$ `i` $\le 2^{cnt}$ |         |
| `_DUMP_NUM(num)`     | `D` + `num` | 1-8 byes | Dump a number to the trace                              | only manual       |
| `_CONDITION(b)`      | `I`/`O`     | 1 bit    | Left value of short circuit `&&`, `\|\|` or `?:`        | `--short-circuit` |
| `_IF`/`_ELSE`        | `I`/`O`     | 1 bit    | The if/else-branch of an if-clause is taken             |                   |
| `_LOOP_START(id)`    |             | 0        | Beginning of a loop (for, while etc.)                   | only manual       |
| `_LOOP_BODY(id)`     | `I`         | 1 bit    | Begin of a loop iteration                               |                   |
| `_LOOP_END(id)`      | `O`         | 1 bit    | End of a loop                                           |                   |
| `_TRACE_OPEN(fname)` |             | 0        | Initialize, write trace to file named `fname`           |                   |
| `_TRACING_PAUSE`     |             | 0        | Pause tracing                                           | only manual       |
| `_TRACING_RESUME`    |             | 0        | Resume tracing                                          | only manual       |
| `_TRACE_CLOSE`       | `E`         | 1 byte   | End of the trace                                        |                   |
| `_TRY(var)`          | `T`         | 1 byte   | C++ try block, saves try-index to local variable `var`  |                   |
| `_CATCH(var)`        | `J` + `num` | ≈2 bytes | C+++ catch block, `num` encodes try with same variable `var` |              |
| `_SETJMP(setjmp(x))` |`T`/`J`+`num`| 1/≈2 bytes | Works as try/catch, use `num` to match catch with try |                   |
| `_FORK(fork())`      | `F` + `num` + `I` | ≈4 bytes | With `fork()` > 0 (parent process); records a fork count `num`|       |
| `_FORK(fork())`      |             + `O` | 0        | With `fork()` = 0 (child); new trace with `num` in file name |        |


An example trace is `C2OC1IIOI`, which includes sub-traces, for example `C1IIO` or `IIO`.


There was another variant which emitted
`L` + (inner loop) + `P` + `num` for loops. A `P` + `num` can take logarithmically less
space then a sequence of `I` and `O`. However, we observed that the number
of loop iterations for most loops is not high enough to make it significant.
Moreover, a sequence of `I` and `O` can be stored more efficient in the binary trace format.