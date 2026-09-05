# Detailed Review of Bug Creation

## Attack Point: Collected and found in the Taint Step.

### Step 1 - Create Hypercall
The following code creates the Attack Point:

Update the source code to write the [attack point hypercall](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/LavaMatchHandler.h#L204-L212). Then you have three calls to make an attack point

[Malloc Attack Point](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/MallocOffByOneArgHandler.h#L50) get matched to functions with the name [malloc](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/MatchFinder.h#L155-L159)

[Printf Attack Point](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/ReadDisclosureHandler.h#L67-L68) is matched to functions with the name [printf that have more than 1 argument](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/MatchFinder.h#L148-L153).

LAVA targets `printf` call sites (global `::printf`) and, for selected arguments, injects a conditional rewrite, e.g. `int x = secret_value; printf("value=%d\n", x);` gets converted to `c int x = secret_value; printf("value=%d\n", (LAVA_TEST(bug) ? &x : x));`

When `LAVA_TEST(bug)` is false, behavior is normal.  
When true, `printf` receives `&x` where `%d` expects an `int` value, creating a varargs type mismatch. This can leak unintended data (or crash), which is why it is treated as a read-disclosure style bug.

[General Memory Corruption](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/LavaMatchHandler.h#L263-L267)


### Step 2 - PANDA captures Hypercall

## Dua

## Bug Creation

## Injection

The first step is to define various functions and macros at the very top; see [here](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/MatchFinder.h#L162-L262), followed by changes from pre-processing.
