## Problem

Errors in ARM assembly output such as:

```
../x264-snapshot-20180806-2245/common/arm/cpu-a.S:73:5: error: predicated instructions must be in IT block
    bxeq lr
```
— often coming in cascades.

## Analysis

There are two modes of execution on 32-bit ARM: full-width 4-byte instruction word ("ARM proper") and shorter (2-byte) instruction word ("Thumb"). The [Windows RT toolchain used by Project Rakko](https://github.com/armdevvel/llvm-mingw) produces abbreviated (Thumb) code.

The goal of introducing the Thumb mode was to allow more compact code (and speed up execution due to fewer instruction cache misses) by extracting most common instructions into a "core", lower-footprint basic instruction set and emulating rare corner cases with sequences of two or more such basic instructions.

One of the features of the "full ARM" sacrificed in Thumb is the ability to predicate an arbitrary instruction with a condition bit.

Condition bits are the common way to implement conditional branching in machine code. Every time the ALU (arithmetic-logic unit) runs a computation and yields a result, certain properties of the result (and of the computation itself) are recorded in the processor status word — just as the result of last command line execution is recorded in the `$?` variable in *nix shells and in `%ERRORLEVEL%` on Windows. These properties commonly include:

* N (Negative) — whether the result (interpreted as a signed integer) is less than zero;
* E (Equal) — whether the result (e.g. the result of a subtraction of two numbers) is zero;
* V (oVerflow) — whether signed arithmetic overflow or underflow occurred (e.g. adding 0x60000000 + 0x60000000, both positive integers, produced 0xc0000000, a negative integer; read [here](http://en.wikipedia.org/wiki/Two%27s_complement) and [here](https://stackoverflow.com/questions/1049722/what-is-twos-complement) about signed integer representation);
* C (Carry) — whether unsigned integer overflow or underflow occurred (e.g. adding 0xc0000000 and 0xc0000000 produced 0x80000000, "carrying" into — or "borrowing" from — the nonexistent "33rd" bit).

Some CPU architectures also support the P (Parity) bit, i.e. whether the result contains an odd number of "1" bits.

Comparison (`cmp`) of two values is a special case of subtraction (`sub`) that doesn't store the result anywhere — only sets the processor flags accordingly. For example, when the CPU compares 0x3 with 0x4, it internally subtracts 0x4 from 0x3, setting the Negative and Carry bits and unsetting the Equal and oVerflow bits. As a result, the same circuitry implements `cmp` and `sub`, saving chip space.

The most well-known predicates are:
* EQ ("equal") and its logical negation NE ("not equal");
* GT (signed "greater then") and its logical negation LE ("less or equal");
* GE (signed "greater or equal") and its logical negation LT ("less than");

The full list of conditional predicates on ARM, with an explanation how individual status bits are combined into them, is available at: https://community.arm.com/arm-community-blogs/b/architectures-and-processors-blog/posts/condition-codes-1-condition-flags-and-codes

The "full ARM" way to conditionally execute an instruction after evaluating a condition is by prefixing the instruction with an if-condition. Regular, unconditionally executed instructions are in fact predicated with a constant condition that is always true (AL — "execute always").

In Thumb, instruction words are narrower (remember, 16 bits instead of 32!) and there is no room for conditional bits. The "Thumb" way to execute an instruction conditionally is to give the instruction pipeline a hint on the form of a special instruction, "ITE" ("if-then-else"). The "ITE" instruction accepts a predicate (such as "eq" or "lt") and places up to 4 subsequent instructions in the "THEN" or "ELSE" branches. E.g. the following assembly code

```
ittet gt
instrGT A
instrGT B
instrLE C
instrGT D
```

executes instrA, instrB and instrG if some previous operation (typically, comparison or subtraction) produced a "greater than \[zero\]" result and instrC if the result was "less or equal \[to zero\]". In addition to listing the predicates as the "T"s and "E"s in the ITE sequence, predicated instructions themselves are suffixed with the literal meaning of the respective predicate. This allows some degree of "handtracking" (since there are no "structural braces" (`{}`) in assembly) and also simplifies "full ARM" compilation of such blocks: the assembler can omit the "ITE" hint entirely.

Unfortunately, the ARM assembler isn't smart enough to generate missing ITE hints when compiling in Thumb mode (i.e. when they are needed). You have to do it yourself.

## Solution

1. Identify a contiguous sequence of instructions based on a single predicate or its direct negation. [Remember](https://github.com/armdevvel/llvm-mingw), EQ is a logical negation of NE, HS of LO,  HI of LS, GE of LT, GT of LE, MI ("minus") of PL ("plus"), VS ("overflow set") of VC ("overflow cleared").

2. Decide which predicate value will become "THEN" and which will become "ELSE". Typically, for clarity, "THEN" is the predicate of the first instruction in a conditional block. "T" and "E" can interleave, as in the above example. 

3. Prepend the conditional block with an `I[TE]+ <then-condition>` instruction.

Done.

### Example

Let's say that there are three instructions in a row causing the error. The first one is predicated with HI ("unsigned higher") and the other two with LS ("unsigned lower or same"). You choose the predicate to be HI. The first instruction becomes a single "T", the other two become "E"s.

You append `itee hi`.

Test, make sure the error has disappeared and then extract a patch. The patch will be purely additive (only insertions, no removals).

### P.S. (trivial, and yet…)

Make sure the `ITE` instruction being added FOLLOWS the arithmetic generating the conditional flags, i.e. `sub` or `cmp`.

No arithmetic can be predicated upon the condition it _itself_ evaluates. If it is itself predicated (i.e. `cmpge`), it belongs to a _previous_ I-T-E conditional block. If you see a `cmpeq` or `cmpge` in the code, you probably need two distinct "ITE" instructions, one above the CMP and one following it. (Unless, of course, it's a smart way of implementing a "while" loop; but then you will see the branch ("goto") and the label in front of the loop body.)

## Validity

Better Thumb support in `as` may include auto-inserting `it+e*` instructions where necessary. As of LLVM 14, however, `as` isn't that smart.