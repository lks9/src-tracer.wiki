Tested: busybox v1.34 and musl v1.2.3

* Set flags and configure musl:

  ```bash
  export SRC_TRACER_DIR=<path-to>/src-tracer/
  export CFLAGS="-Wno-error -L${SRC_TRACER_DIR}/lib -I${SRC_TRACER_DIR}/include -no-integrated-cpp -B${SRC_TRACER_DIR}/cc_wrapper"
  export SRC_TRACER=""

  ./configure
  ```

* Patch musl: In `config.mak` add `-lsrc_tracer` to `LIBCC`.
In `src/string/strlen.c`, `src/string/strchrnul.c` and
`src/string/stpcpy.c` replace `#ifdef __GNUC__` by `#if false`.
The latter is a workaround for angr to ignore address alignments (see [angr#3883](https://github.com/angr/angr/issues/3883)).

* Make (text trace mode) and install:
  ```bash
  export SRC_TRACER="-D_TRACE_MODE"
  make
  sudo make install
  ```

* Follow steps 2 and 3 from https://www.openwall.com/lists/musl/2014/08/08/13
to configure busybox to compile statically linked against musl.

* Before you run `make`, add `src_tracer` to the `CONFIG_EXTRA_LDLIBS`
in `.config`:

  ```
  CONFIG_EXTRA_LDLIBS="src_tracer"
  ```

* Run:

  ```bash
  make
  ```

  When you get a lot of

  ```
  warning: ISO C90 forbids mixed declarations and code [-Wdeclaration-after-statement]
  ```
  then the instrumatation is working as it should! You could silent these by
  commenting out the following line in `Makefile.flags`:
  ```
  CFLAGS += $(call cc-option,-Wdeclaration-after-statement,)
  ```

* Once we compiled it successfully, you don't need the stripped version.
  So just rename:

  ```bash
  mv busybox_unstripped busybox_trace
  ```

* Et voila!

* To record some trace:

  ```bash
  ./busybox_trace echo hello
  ```

  The trace will be somewhere, in my case `~/.src_tracer/2023-04-28-153959-appletlib.c.trace`.

* Print the trace into a file:

  ```bash
  ${SRC_TRACER_DIR}/print_trace.py ~/.src_tracer/2023-04-28-153959-appletlib.c.trace > ~/.src_tracer/echo.trace.txt
  ```

* Now we are back to compile musl in retrace mode (same `CFLAGS` but with `-mbranch-cost=5` to the maximum
  because state splitting _really_ slows down retracing):

  ```bash
  export SRC_TRACER_DIR=<path-to>/src-tracer/
  export CFLAGS="-Wno-error -O3 -mbranch-cost=5 -L${SRC_TRACER_DIR}/lib -I${SRC_TRACER_DIR}/include -no-integrated-cpp -B${SRC_TRACER_DIR}/cc_wrapper"
  export SRC_TRACER=""
  ./configure
  ```
  Then in `config.mak` add `-lsrc_tracer` to `LIBCC`.
  ```bash
  export SRC_TRACER="-D_RETRACE_MODE"
  make clean
  make
  sudo make install
  ```

* Compile busybox in retrace mode:

  ```bash
  make clean
  make
  mv busybox_unstripped busybox_retrace
  ```

* Replay trace:

  ```bash
  ${SRC_TRACER_DIR}/retrace.py busybox_retrace ~/.src_tracer/echo.trace.txt
  ```

  Retracing took 42 min on my computer.