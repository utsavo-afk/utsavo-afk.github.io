---
title: "Six bits, eighteen functions: the nand2tetris ALU"
published: 2026-11-30
description: "Finishing nand2tetris Project 2 with the ALU: a detour through two's complement, how 0, 1 and −1 fall out of six control bits, and the zr and ng flags."
image: ./alu-pipeline.png
tags: [nand2tetris, Computer Architecture, Boolean Arithmetic, HDL]
category: Learning
draft: false
---

[Last time](/posts/nand2tetris-04-adders/) I built the adders and said the only chip left in Project 2 was the
ALU. It's done now and all of Project 2 passes, but I'll be honest up front: this one confused me. I got stuck on
two's complement, and in the end I asked for the solution instead of deriving it myself. This post is me working
through what I was shown, so I actually understand it.

## Where things stand

| | |
|---|---|
| Built today | `ALU` |
| Project 2 total | **5 of 5 chips done** |
| Next | Project 3: sequential logic and memory |

```txt title="Terminal"
$ ./HardwareSimulator.sh ../projects/2/ALU.tst
End of script - Comparison ended successfully
```

## What the ALU does

The ALU takes two 16-bit inputs, `x` and `y`, and six control bits. The book says it computes one of 18 functions:
`0`, `1`, `-1`, `x`, `y`, `!x`, `x + 1`, `x - y`, `x | y` and so on. My first thought was that I'd need a circuit
for each one and a big mux to pick between them.

That's wrong. There's only one circuit: a pipeline of four small stages, each switched on or off by control bits.

![The ALU pipeline: x goes through zx and nx, y goes through zy and ny, then f picks x & y or x + y, then no optionally flips the result. ng and zr come from out.](./alu-pipeline.png)

1. **zx, nx:** maybe set x to zero, then maybe flip every bit of it
2. **zy, ny:** the same for y
3. **f:** compute either `x & y` or `x + y`
4. **no:** maybe flip every bit of the result

The 18 functions are just the 18 settings of those six bits that happen to give something useful.

## Detour: what is `1111111111111111`?

Before I could follow how `-1` comes out, I had to understand this. Flipping a zero gives all ones. Is that a big
number or a negative one?

My first answer was **65535**, which is right if you read the bits as unsigned. But the ALU works in **two's
complement**, and there the top bit is special. Bit 15, the MSB, is the only bit with a **negative** weight:

| bit | 15 | 14 | 13 | … | 1 | 0 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| weight | **−2¹⁵ = −32768** | 2¹⁴ | 2¹³ | … | 2 | 1 |

So with all 16 bits set:

$$
-32768 + \underbrace{(16384 + 8192 + \dots + 2 + 1)}_{2^{15} - 1 \;=\; 32767} = -1
$$

There's a simpler check too: add 1 to all ones. Every bit carries, everything becomes 0, and the last carry falls
off the end. Whatever plus 1 is 0 has to be −1.

A few more values to make it stick:

| bits | value |
|---|:-:|
| `1000000000000000` | −32768 (most negative) |
| `0111111111111111` | +32767 (most positive) |
| `1111111111111111` | −1 |
| `1111111111111110` | −2 |

Two rules I took away from this:

- **All ones is always −1**, at any width.
- **`!a = −a − 1`**: flipping every bit gives the negative, minus one. For example, `!0 = −1`.

## Getting 0, −1 and 1

Here are the three constants, which are also the first three rows of the test:

| | zx | nx | zy | ny | f | no |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **0** | 1 | 0 | 1 | 0 | 1 | 0 |
| **−1** | 1 | 1 | 1 | 0 | 1 | 0 |
| **1** | 1 | 1 | 1 | 1 | 1 | 1 |

- **0:** zero both inputs, add them: 0 + 0 = 0.
- **−1:** zero both, flip only x to get −1, then add: −1 + 0 = −1.
- **1:** the tricky one. Nothing in the pipeline produces 1 directly. But you can make −1 on *both* sides, add them
  to get −2, then flip the result. By the rule above, `!(−2) = 2 − 1 = 1`.

![Making 1: zero both inputs, flip both to −1, add to get −2 (1111…1110), then flip the result to get 0000…0001](./alu-one.png)

Here's that row in the simulator. The internal pins show each stage: `x2` and `y2` are both −1, `xplusy` is −2, and
`notfout` (the flipped result) is 1, which goes out on `out`:

![The Hardware Simulator after the "Compute 1" step: all six control bits are 1, internal pins x2 = −1, y2 = −1, xplusy = −2, notfout = 1, and out = 1](./sim-const-1.png)

### What about `x | y` and `y − 1`?

The pipeline has no OR and no subtraction, so I wondered whether I had to build those as extras. I didn't. They fall
out of the same stages:

- **`y − 1`** (`001110`): zero x and flip it to get −1, leave y alone, add. That's −1 + y.
- **`x | y`** (`010101`): this is De Morgan's law, $a \lor b = \lnot(\lnot a \land \lnot b)$. Flip both inputs, AND
  them, flip the result.

The last row of the test is exactly that, with x = 17 and y = 3. You can follow De Morgan through the internal pins:
`x2 = −18` (that's !17), `y2 = −4` (!3), `xandy = −20`, and flipping that gives `19`. In binary, `10001 | 00011 =
10011`, which is 19.

![The simulator at the end of the test, on the x | y row: x = 17, y = 3, internal pins x2 = −18, y2 = −4, xandy = −20, notfout = 19, out = 19, and the status bar reads "End of script - Comparison ended successfully"](./sim-pass.png)

Once the pipeline is right, all 18 rows pass with no special cases.

## The HDL

Each stage is a `Mux16` choosing between "leave it" and "change it":

```txt title="ALU.hdl"
PARTS:
// x input: zero it, then optionally flip it
Mux16(a=x, b=false, sel=zx, out=x1);
Not16(in=x1, out=notx1);
Mux16(a=x1, b=notx1, sel=nx, out=x2);

// y input: zero it, then optionally flip it
Mux16(a=y, b=false, sel=zy, out=y1);
Not16(in=y1, out=noty1);
Mux16(a=y1, b=noty1, sel=ny, out=y2);

// f: choose x & y or x + y
And16(a=x2, b=y2, out=xandy);
Add16(a=x2, b=y2, out=xplusy);
Mux16(a=xandy, b=xplusy, sel=f, out=fout);

// no: optionally flip the result
Not16(in=fout, out=notfout);
Mux16(a=fout, b=notfout, sel=no, out=out, out[15]=ng, out[0..7]=outlo, out[8..15]=outhi);

// zr: out is zero when none of its 16 bits is 1
Or8Way(in=outlo, out=anylo);
Or8Way(in=outhi, out=anyhi);
Or(a=anylo, b=anyhi, out=anyone);
Not(in=anyone, out=zr);
```

`b=false` on a 16-bit pin sets every bit to 0, the opposite of the `true` trick from
[the Inc16 section](/posts/nand2tetris-04-adders/#try-2-an-incrementer-that-decrements) last time.

Notice that the chip computes *both* `x & y` and `x + y` every time and throws one away. Hardware doesn't skip work
the way an `if` does. Both circuits exist and both run, and the mux just picks which result to keep.

## The flags: zr and ng

The ALU also reports two facts about its result. The CPU will use these later for jumps like "jump if zero" and
"jump if negative":

- **ng** = 1 if `out` is negative
- **zr** = 1 if `out` is zero

![The last Mux16 drives out, sends out[15] straight to ng, and sends the two bytes to two Or8Ways, which are combined by an Or and flipped by a Not to give zr](./alu-flags.png)

**ng needs no gates at all.** From the two's complement table: if bit 15 is 1 the number is negative, if it's 0 it
isn't. So `out[15]=ng` wires the sign bit straight to the flag.

**zr** asks "are all 16 bits 0?", which is the same as "is no bit 1?". `Or8Way` (from
[Project 1](/posts/nand2tetris-03-multi-way-chips/)) only takes 8 inputs, so the output is split into two bytes,
each byte gets an `Or8Way`, an `Or` combines them, and a `Not` turns "some bit is 1" into "it's zero". Using only one
`Or8Way` would get `0000000100000000` wrong.

### Why the output is split in the Mux line

I couldn't feed `out` into the `Or8Way`s, because inside a chip you **can't read back from its own output pin**.
The fix is to have the last `Mux16` drive several things at once:

```txt
Mux16(..., out=out, out[15]=ng, out[0..7]=outlo, out[8..15]=outhi);
```

It's the same rule as last time: you slice on the **left** of `=`, the part's own pin. That gives one full copy to
`out`, the sign bit to `ng`, and two 8-bit internal wires for the zero check.

## What I'm taking away

I said at the start that I asked for this solution, and the plan is to come back to it. Once I'm further along
(the CPU in Project 5 uses this chip directly), I'll delete the `PARTS` section and rebuild it from memory. If I can
do that, I understand it.

## Cheat sheet

- **The ALU is one pipeline, not 18 circuits:** zero/flip x, zero/flip y, AND or ADD, flip the result.
- **Two's complement:** bit 15 weighs −32768, every other bit is positive. All ones is −1.
- **`!a = −a − 1`**, which is how `1` comes out: `!(−1 + −1) = !(−2) = 1`.
- **De Morgan** gives OR from AND: $a \lor b = \lnot(\lnot a \land \lnot b)$.
- **ng is just `out[15]`.** **zr** is "no bit is 1": two `Or8Way`s, an `Or` and a `Not`.
- **You can't read your own output pin.** Fan it out from the part that drives it: `out=out, out[15]=ng, …`.

## Next

Project 3. Everything so far has been *combinational*: the output depends only on the current input. Next come
flip-flops, registers and RAM, chips that can remember.
