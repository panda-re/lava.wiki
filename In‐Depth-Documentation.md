# Attack Point: defining where to exploit the vulnerability

## PANDA captures Hypercall
The Attack Point in the Query step is defined [here](https://github.com/panda-re/lava/blob/master/tools/include/pirate_mark_lava.h#L17-L28), and the matching PANDA code is [here on the attack_point function](https://github.com/panda-re/panda/blob/dev/panda/plugins/pri_taint/pri_taint.cpp#L395-L409), 
where it just writes the data to the PANDA log.

When updating the source code to track [Attack Points, LAVA uses the LavaAtpQuery function to create the function for Attack Point Hypercall](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/LavaMatchHandler.h#L204-L212)

## Attack Point Types and how to assign them on the Query Step
The attack point type has an enum, defined [in C++](https://github.com/panda-re/lava/blob/master/tools/lavaODB/include/lava.hxx#L452-L460); there is an identical duplicate in Python.

The following code creates the Attack Point for querying the source code:

[Type 0 - Function Arg](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/FunctionArgHandler.h), uses this generic [AttackExpression function, which calls LavaAtpQuery](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/LavaMatchHandler.h#L214-L302)

LavaTool first reads the `fninstr` file, which lists whitelisted functions that can be targeted. When iterating through the list of whitelisted functions, it adds an attack point query for each of the functions.

[Type 1 - Pointer Read](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/MemoryAccessHandler.h) uses this generic [AttackExpression function, which calls LavaAtpQuery](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/LavaMatchHandler.h#L214-L302)

This attack point matches any array indexing or pointer dereference expression (x[i], *p, or arr[offset]) where the memory location is being read (i.e., it does not appear on the left-hand side of an assignment).

```C
// Original
FILE *f = fopen(argv[1], "rb");

// Injected Query Point
FILE *f = fopen(argv[1 + ({vm_lava_attack_point(44, 0, 1); 0;})], "rb");
```

Bug Injection Impact: During Phase II, LAVA modifies the index or pointer arithmetic offset using DUA bytes (index + offset). When triggered, this causes an Out-of-Bounds (OOB) Read, allowing an attacker to leak sensitive memory off the stack/heap or trigger a segmentation fault.

[Type 2 - Pointer Write](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/MemoryAccessHandler.h) uses this generic [AttackExpression function, which calls LavaAtpQuery](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/LavaMatchHandler.h#L214-L302)

This attack point matches array indexing or pointer dereference expressions (x[i] = val or *p = val) where memory is being written to. The AST matcher detects this when the rhs (right-hand side) node of an assignment expression is bound.

```C
// Original
buffer[i] = data;

// Injected Query Point
buffer[i + ({vm_lava_attack_point(52, 0, 2); 0;})] = data;
```

Bug Injection Impact: During Phase II, corrupting the index expression forces the program to write data to an unintended memory address. This creates an Out-of-Bounds (OOB) Write, allowing corrupted execution state, stack/heap buffer overflows, or arbitrary code execution.

[Type 3 - Query Point](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/PriQueryPointHandler.h#L302-L310), so technically, this Attack Point is defined when creating DUAs. 

[Type 4 - Printf Attack Point](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/ReadDisclosureHandler.h#L67-L68) is matched to functions with the name [printf that have more than 1 argument](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/MatchFinder.h#L148-L153).

LAVA targets `printf` call sites (global `::printf`) and, for selected arguments, injects a conditional rewrite, e.g., `int x = secret_value; printf("value=%d\n", x);` gets converted to `c int x = secret_value; printf("value=%d\n", (LAVA_TEST(bug) ? &x : x));`

When `LAVA_TEST(bug)` is false, behavior is normal.  
When true, `printf` receives `&x` where `%d` expects an `int` value, creating a varargs type mismatch. This can leak unintended data (or crash), which is why it is treated as a read-disclosure style bug.

[Type 5 - Malloc Attack Point](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/MallocOffByOneArgHandler.h#L50) get matched to functions with the name [malloc](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/MatchFinder.h#L155-L159)

So when something like `malloc(sizeof(file_entry)` is found, it would add an attack point as follows `malloc(sizeof(file_entry) + ({vm_lava_attack_point(17, 0, 5); 0;}));` to query. But when it comes time to inject the bug, it modifies the input value to be lower than expected to cause a memory error.

# Dua

## Defining a Dua in Taint Step
The variables are tainted [here](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/PriQueryPointHandler.h#L282-L289). The code [here](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/MatchFinder.h#L100-L109) determines which variables to taint.

LAVA uses Clang AST Matchers and the Clang Rewriter API to insert `vm_lava_pri_query_point hypercall` invocations into the target C source code during compile-time parsing.

1. AST Matching: The matcher stmt(hasParent(compoundStmt())) traverses the C AST and locates every individual statement inside a block/scope { ... }, binding each matched node to the key "stmt".

2. Handler Callback: For every matched statement, Clang invokes PriQueryPointHandler::handle(). The handler extracts the statement's location (filename and line number) from the Clang SourceManager.

3. Hypercall String Construction: The handler generates a string representation of the hypercall, formatting it as a standard C function call:
```C
; vm_lava_pri_query_point(ast_loc_id, line_num, lava_chaff_var_2);
```

4. Source Rewriting: LAVA passes the generated string to Clang's source-rewriting engine (Mod.Change(toSiphon).InsertBefore(...)), which places the hypercall text directly into the source buffer immediately before the target statement.

Note that it is the [PANDA hypercall](https://github.com/panda-re/panda/blob/dev/panda/plugins/pri_taint/pri_taint.cpp) that pauses execution and computes taint analysis of in-scope variables, etc.

## Understanding the PANDA Log in generating DUAs
Every `vm_lava_pri_query_point hypercall` in PANDA creates at least one PANDA log entry for `taintQueryPri`. To see the full PANDA log, see the full [toy trace](https://andrewquijano.github.io/files/panda_logs/queries-toy.json)

Also, analyze the following C files:

[toy-preproc.txt](https://github.com/user-attachments/files/31965814/toy-preproc.txt)

[toy-query.txt](https://github.com/user-attachments/files/31965833/toy-query.txt)

[toy-injected.txt](https://github.com/user-attachments/files/31965837/toy-injected.txt)

1. **Addressing line mismatch:** the first step is to pre-process the code; see `toy-preproc.c` as an example.

2. Show how data is processed (first two taintquery), with examples from the JSON

3. Explain the Unique Labelset

4. Explain the TCN and Liveness how its obtained from PANDA.

## Dua Bytes

# Bug Generation: From ATPs and DUAs
Currently, LAVA attempts to create a Bug once an attack point is found.


# Injection

The first step is to define various functions and macros at the very top; see [here](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/MatchFinder.h#L162-L262), followed by changes from pre-processing.

## Creating Dataflow
A Key step is to create the data_flow array. To do this, it had to update the source code in various spots. First, it leverages the generalized [AddArgGen](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/LavaMatchHandler.h#L99-L135) function and applies it to various locations.

| AST Node | Target Code Element | Rewritten Example | Code
| :--- | :--- | :--- | :--- |
| **`FunctionDecl`** | Real function prototypes/definitions | `void foo(int x)` -> `void foo(int *data_flow, int x)` | [code](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/FuncDeclArgAdditionHandler.h)
| **`FieldDecl`** | Struct/union function pointer members | `struct { int (*cb)(int); }` -> `struct { int (*cb)(int *data_flow, int); }` | [code](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/FieldDeclArgAdditionHandler.h)
| **`VarDecl`** | Standalone function pointer variables | `int (*fp)(int);` -> `int (*fp)(int *data_flow, int);` | [code](https://github.com/panda-re/lava/blob/master/tools/lavaTool/include/VarDeclArgAdditionHandler.h)

The FunctionDecl also does the following:
1. Add new chaff variables to track the stack address throughout program execution
2. In the main function, it initializes the dataflow as shown in an example below:
```C
int data[35] = {0};
int *data_flow= &data;
```

