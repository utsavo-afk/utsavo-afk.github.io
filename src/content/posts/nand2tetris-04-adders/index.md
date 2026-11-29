---
title: "Teaching gates to count: adders in nand2tetris Project 2"
published: 2026-11-29
description: "The first four chips of nand2tetris Project 2: HalfAdder, FullAdder, Add16 and Inc16, plus a carry wire I tried to reuse and an incrementer that decremented."
image: ./ripple.png
tags: [nand2tetris, Computer Architecture, Boolean Arithmetic, HDL]
category: Learning
draft: false
---

[Project 1](/posts/nand2tetris-03-multi-way-chips/) was all about logic and routing: gates that compute a Boolean
function, and muxes that pick between inputs. Project 2 is the first time the chips do **arithmetic**. Today I built
the adders, and the only thing left in the project is the ALU.

The theme hasn't changed: a 16-bit chip is a lot of 1-bit chips wired together. What's new is that the bits now
*talk to each other*. In `And16` every bit was independent. In an adder, each bit hands a carry to the next one.

## Where things stand

| | |
|---|---|
| Built today | `HalfAdder`, `FullAdder`, `Add16`, `Inc16` |
| Project 2 total | **4 of 5 chips done** |
| Next | The ALU |

```txt title="Terminal"
$ ./HardwareSimulator.sh ../projects/2/Inc16.tst
End of script - Comparison ended successfully
```

| Chip | Test |
|---|---|
| `HalfAdder` `FullAdder` | ✅ |
| `Add16` `Inc16` | ✅ |
| `ALU` | not yet |

## HalfAdder: adding two bits

Adding two bits gives a 2-bit answer: `1 + 1 = 10`. So the chip has two outputs, the `sum` bit and the `carry` bit.

| a | b | carry | sum |
|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 |

Each column is one I already know. `carry` is 1 only when both inputs are 1, which is `And`. `sum` is 1 when the
inputs differ, which is `Xor`.

```txt title="HalfAdder.hdl"
PARTS:
And(a=a, b=b, out=carry);
Xor(a=a, b=b, out=sum);
```

## FullAdder: adding three bits

A half adder can only do the lowest column of a sum. Every other column has *three* bits to add: `a`, `b`, and the
carry coming in from the column to its right. Three bits add up to at most `1 + 1 + 1 = 11`, so two outputs are
still enough.

- **carry** is 1 when **at least two** of the three inputs are 1 (a majority vote):
  $(a \land b) \lor (b \land c) \lor (a \land c)$
- **sum** is 1 when an **odd number** of inputs are 1, which is Xor applied twice: $a \oplus b \oplus c$

```txt title="FullAdder.hdl"
PARTS:
// carry: at least two inputs are 1
And(a=a, b=b, out=aAndb);
And(a=b, b=c, out=bAndc);
And(a=a, b=c, out=aAndC);
Or(a=aAndb, b=bAndc, out=aAndbOrBAndc);
Or(a=aAndbOrBAndc, b=aAndC, out=carry);

// sum: an odd number of inputs are 1
Xor(a=b, b=c, out=bXorc);
Xor(a=a, b=bXorc, out=sum);
```

The usual textbook version is two `HalfAdder`s and an `Or`. I wrote mine straight from the two rules above instead.
It's the same function and it passes the same test, just with more gates (see the cost table below).

## Add16: a chain of carries

To add two 16-bit numbers, do what you'd do on paper: add column by column from the right and carry into the next
column. Bit 0 has no carry coming in, so it gets a `HalfAdder`. Bits 1 to 15 each get a `FullAdder` that takes the
previous column's carry. This is called a **ripple-carry adder**, because the carry ripples from right to left.

![Add16 as a ripple-carry chain: a HalfAdder for bit 0, FullAdders for bits 1 to 15, carries c1 to c15 between them, and c16 dropped](./ripple.png)

### Mistake: one carry wire for everything

My first try had the right shape but the wrong wiring:

```txt title="Add16.hdl (first try)"
PARTS:
HalfAdder(a=a[0], b=b[0], sum=out[0], carry=temp);
FullAdder(a=a[1], b=b[1], c=temp, sum=out[1], carry=temp);
FullAdder(a=a[2], b=b[2], c=temp, sum=out[2], carry=temp);
// …
```

I was thinking of `temp` like a variable in a loop, overwritten on each step. But that's the same mistake as
[last time](/posts/nand2tetris-03-multi-way-chips/#mistake-1-one-wire-one-driver): **a wire can have only one
driver**, and here three parts were all driving `temp`. It's worse than that, too. The second adder *reads* `temp`
and *writes* `temp`, so its output would feed back into its own input.

![First try: three adders all drive temp and two read it back; fixed: a separate wire c1, c2, c3 for each carry](./onecarry.png)

In code, a loop runs the same instructions again and again, one step at a time. Hardware doesn't do steps. All 16
adders exist at once, and each one needs its own wire to the next:

```txt title="Add16.hdl"
PARTS:
HalfAdder(a=a[0], b=b[0], sum=out[0], carry=c1);
FullAdder(a=a[1], b=b[1], c=c1, sum=out[1], carry=c2);
FullAdder(a=a[2], b=b[2], c=c2, sum=out[2], carry=c3);
// … one FullAdder per bit …
FullAdder(a=a[15], b=b[15], c=c15, sum=out[15], carry=c16);
```

### Where does the last carry go?

`c16` isn't connected to anything. That's on purpose: `Add16` has 16 output bits, so a carry out of bit 15 has
nowhere to go and is dropped. That's **overflow**. The answer wraps around, just as a 16-bit integer does in C:

```txt
  1111111111111111
+ 0000000000000001
= 0000000000000000   (the 1 carried out of bit 15 is lost)
```

The chip has no idea whether you meant these bits as signed or unsigned. In two's complement, `1111111111111111`
is −1, so this sum is −1 + 1 = 0, which is right. Signed and unsigned addition are the same circuit.

## Inc16: adding a constant

`Inc16` computes `out = in + 1`. With `Add16` done, the whole chip is one `Add16` part, where one input is `in` and
the other is the number 1. Getting that single line right took me three tries, and each one taught me some HDL.

### Try 1: pins that don't exist

```txt title="Inc16.hdl (try 1)"
Add16(a=a[0..15], b=b[0..15], out=out[0..15]);
```

In `name=value`, the **left** side is a pin of the part (Add16's `a`) and the **right** side is a wire in *this*
chip. Inc16 only has `in` and `out`, so the `a` and `b` on the right referred to nothing. The fix is `a=in`. The
slices weren't needed either: when both sides are 16 bits, `out=out` is enough.

### Try 2: an incrementer that decrements

```txt title="Inc16.hdl (try 2)"
Add16(a=in, b=true, out=out);
```

When you connect `true` to a 16-bit bus, it sets *every* bit to 1. That makes `b` equal to `1111111111111111`,
which is −1 in two's complement, as we just saw. So this chip computed `in − 1`.

### Try 3: set one bit

The number 1 has exactly one bit set: bit 0, the $2^0$ place. HDL lets you connect to part of a pin on the left
side, and any input bits you don't connect default to 0:

```txt title="Inc16.hdl"
PARTS:
Add16(a=in, b[0]=true, out=out);
```

![b=true sets all 16 bits, which is −1; b[0]=true sets only bit 0, which is 1](./inc16-b.png)

This makes `b = 0000000000000001`. Nothing else is needed: the carry chain inside `Add16` handles cases like
`0111 + 0001 = 1000` by itself.

I was confused at first about how to "make" a 16-bit bus for the constant. You don't make it. `b` already exists,
because Add16's interface declares it as 16 bits. All you do is choose which of its bits are true. Here are the
rules as I understand them now:

- **The left of `=` is the part's own pin.** It already exists, and you can slice it: `b[0]`, `sel[0..1]`.
- **The right of `=` is a wire in your chip:** one of its `IN`/`OUT` pins, a constant `true`/`false`, or an
  internal wire.
- **Internal wires come into existence when you name them,** with the width of whatever drives them. You can't
  slice them, so if you only need part of an output, slice it on the left: `out[0..7]=low`.

## What these chips cost

Same counting as before (Not = 1, And = 2, Or = 3, my Xor = 9):

| Chip | Built from | Nands |
|---|---|:-:|
| HalfAdder | And + Xor | 2 + 9 = **11** |
| FullAdder | 3 × And + 2 × Or + 2 × Xor | 6 + 6 + 18 = **30** |
| Add16 | HalfAdder + 15 × FullAdder | 11 + 450 = **461** |
| Inc16 | Add16 | **461** |

Two things stand out. First, the textbook `FullAdder` (2 × HalfAdder + Or) would be 25, and with the 4-Nand Xor it
gets much cheaper, so my majority-vote version is the expensive one. Second, `Inc16` pays for a full 16-bit adder
even though one of its inputs is a fixed constant. A real chip designer would simplify that away. nand2tetris
doesn't care, but it's a good reminder that reusing a black box costs gates.

There's also a hidden cost the simulator doesn't show. In a ripple-carry adder, bit 15 can't settle until the
carry has gone through all 15 adders below it. It's the same chain-versus-tree problem as `Or8Way`, only now
it's on the critical path of every addition. Real CPUs use faster designs, like carry-lookahead adders, to work
around it.

## Cheat sheet

- **Half adder:** `sum = a Xor b`, `carry = a And b`.
- **Full adder:** `carry` = at least two inputs are 1, `sum` = an odd number of inputs are 1.
- **Ripple-carry:** a `HalfAdder` for bit 0, then a `FullAdder` per bit, with **a new wire for every carry**.
- **Overflow:** the carry out of the top bit is dropped. The same circuit does signed and unsigned addition.
- **`true` on a bus sets every bit**, which is −1. To build a constant, set single bits with `b[i]=true`. The rest
  default to 0.
- **Left of `=` is the part's pin (you can slice it), right of `=` is your wire (you can't slice an internal one).**

## Next

The ALU. It takes two 16-bit inputs and six control bits, and those bits pick which of 18 functions it computes.
It's the biggest chip so far, and it's built from almost everything in this series: the 16-bit gates, the muxes
and `Add16`.
