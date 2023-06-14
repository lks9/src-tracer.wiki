1. Add to each source file
   ```C
   #include <src_tracer/_after_instrument.h>
   ```
2. Add macros to the respective code blocks. A list of all macros is given below.
3. Add `_TRACE_OPEN(fname)` and optionally `_TRACE_CLOSE` to the main function.

For an example instrumentation, run the `instrumenter.py` on
the original `checksum.c` (instructions below).
The `instrumenter.py` also creates a sqlite database to store all functions together with their
`num` as `cflow_functions.db`.

### Assertion Checking

You can add assertions anywhere to the sources, either to the original files
or after the instrumentation process. Usage:

```C
#include <src_tracer/ghost.h>
ASSERT(bool_expr);
ASSUME(bool_expr);
PROPOSE("some name", bool_expr);
```

Assertions, assumptions and propositions are ignored when not in retrace mode. Assertions are checked after retracing. Assumptions are added as constraint while retracing. Propositions are inactive when running `retrace.py` unless you enable them with `--assert "some name"` or `--assume "some name"`.


### Trace Format

The instrumentation consists of macros added to the source code.
Each element consists of one capital letter + an optional hex `num` in lower case.
Elements are written sequentially without any separator.

| Macro                | Abbriviation| Size     | Explanation                                             |
|----------------------|-------------|----------|---------------------------------------------------------|
| `_FUNC(num)`         | `F` + `num` | ≈3 bytes | Function call, use `num` to distinguish functions       |
| `_RETURN`            | `R`         | ≈3 bytes | Function return                                         |
| `_SWITCH(num)`       | `D` + `num` | 1-8 byes | Jump to case indicated with `num` in a switch-clause    |
| `_DUMP_NUM(num)`     | `D` + `num` | 1-8 byes | Dump a number to the trace                              |
| `_CONDITION(b)`      | `T`/`N`     | 1 bit    | Left value of short circuit operation `&&`, `\|\|` or `?:`|
| `_IF`/`_ELSE`        | `T`/`N`     | 1 bit    | The if/else-branch of an if-clause is taken             |
| `_LOOP_START(id)`    |             | 0        | Beginning of a loop (for, while etc.)                   |
| `_LOOP_BODY(id)`     | `T`         | 1 bit    | Begin of a loop iteration                               |
| `_LOOP_END(id)`      | `N`         | 1 bit    | End of a loop                                           |
| `_TRACE_OPEN(fname)` |             | 0        | Initialize, write trace to file named `fname`           |
| `_TRACE_PAUSE(ctx)`  |             | 0        | Pause tracing, save trace state to `ctx`                |
| `_TRACE_RESUME(ctx)` |             | 0        | Resume tracing from `ctx`                               |
| `_TRACE_CLOSE`       | `E`         | 1 byte   | End of the trace                                        |
| `_TRY(idx)`          | `S` + `num` | ≈4 bytes | Try block with `idx`                                    |
| `_CATCH(idx)`        | `L` + `num` | ≈4 bytes | Catch block with matching `idx`                         |
| `_SETJMP(setjmp(x))` |`S`/`L`+`num`| ≈4 bytes | Records a matching `idx` similar to try/catch           |
| `_FORK(fork())`      | `G` + `num` | ≈4 bytes | With `fork()` > 0 (parent process); records a fork `idx`|
| `_FORK(fork())`      |             | 0        | With `fork()` = 0 (child); new trace with `idx` in filename|


An example trace is `F2NF1TTNT`, which includes sub-traces, for example `F1TTN` or `TTN`.

Note that some function numbers are reserved.

There was another variant which emitted
`L` + (inner loop) + `P` + `num` for loops. A `P` + `num` can take logarithmically less
space then a sequence of `T` and `N`. However, we observed that the number
of loop iterations for most loops is not high enough to make it significant.
Moreover, a sequence of `T` and `N` can be stored more efficient in the binary trace format.
