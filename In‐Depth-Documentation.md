# Detailed Review of Bug Creation

## Attack Point: Collected and found in the Taint Step.

### Step 1 - Create Hypercall
The following code creates the Attack Point:

Update the source code to write the [attack point hypercall](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/LavaMatchHandler.h#L204-L212). Then you have three calls to make an attack point

[Malloc Attack Point](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/MallocOffByOneArgHandler.h#L50)

[Printf Attack Point](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/ReadDisclosureHandler.h#L67-L68)

[General Memory Corruption](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/LavaMatchHandler.h#L263-L267)


### Step 2 - PANDA captures Hypercall

## Dua

## Bug Creation

## Injection

The first step is to define various functions and macros at the very top; see [here](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/MatchFinder.h#L162-L262), followed by changes from pre-processing.
