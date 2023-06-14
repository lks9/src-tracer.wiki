1. Add to each source file
   ```C
   #include <src_tracer/_after_instrument.h>
   ```
2. Add macros to the respective code blocks. A list of all macros is given in [[Trace Format]].
3. Add `_TRACE_OPEN(fname)` and `_TRACE_CLOSE` to the main function.

For an example instrumentation, run the `instrumenter.py` on
the original `checksum.c` (instructions in README.md).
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