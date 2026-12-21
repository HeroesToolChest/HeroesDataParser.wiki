Many numbers in the gamestrings go up with the hero's level. The gamestrings show such a number at level 0, written as a level expression, `{{value:formula:precision}}`, followed by a scaling token in its own tag:

```html
Muradin restores <c val="bfd4fd" hlt-name="#TooltipNumbers">{{55:scaled(55.3,0.0400390625):0}}</c><c val="a7a7a7" hlt-name="#ColorGray">~~0.04~~</c> Health per second...
```

The scaling token, `~~0.04~~`, is the scaling as the data writes it, e.g. `0.04` is +4% per level. The exact change from one level to the next is described in [How the Game Scales a Number](#how-the-game-scales-a-number).

The level expression has what's needed to work out the number at any level:

| Part | Description |
| --- | --- |
| `value` | The value the tooltip shows at level 0, e.g. `55`. |
| `formula` | How the game works out the value, e.g. `scaled(55.3,0.0400390625)` or `scaled(31,0.0400390625)*48`. |
| `precision` | The number of decimal places the result of the whole formula is rounded to. |

The parts are split by the first and last `:`. The formula, the precision, and the scaling token always use a period as the decimal separator, whatever the locale; the value is in the locale's number format, e.g. `3,75` in German. A `%` after the value goes between the level expression and the scaling token.

HDP's hero and unit data have numbers that go up with the level too, such as life, life regen, and attack damage. Each has a formula in the same form as a level expression's, except that a regen's formula uses `scaledRegen(base,scaling)` instead of `scaled(base,scaling)`. See [Other Numbers That Scale](#other-numbers-that-scale).

This page explains how to work out these numbers at any level, gives implementations in pseudocode, C#, TypeScript, PHP, C++, Python, and Rust, and lists values read in game to check yours against.

Getting the exact number the game shows takes some care. The game doesn't work with ordinary decimal numbers: it stores each number in steps of 1/4096, scales it one level at a time, and rounds down at every level. Life regen has an extra rule on top of that. The rest of this page covers all of it. If an approximate value is enough, [A Naive Implementation](#a-naive-implementation) is much simpler.

## A Naive Implementation
A naive implementation skips the formula. It takes the number at level 0 and its scaling as they're shown, and multiplies the number by `1 + scaling` once per level with ordinary floating-point numbers:

```text
function naiveAtLevel(number, scaling, level)
    return number × (1 + scaling)^level
```

Then round the result the way the number is shown, e.g. to the level expression's `precision`, or up for life, as in [Other Numbers That Scale](#other-numbers-that-scale). The number and its scaling come from:
- **The gamestrings:** the value shown at level 0 and the scaling token, e.g. `55` and `0.04` in Muradin's example at the top.
- **HDP's hero and unit data:** each number and its scaling as the data writes them, e.g. `life.amount` and `life.scale`, `life.regenRate` and `life.regenScale`, or `weapons[].damage` and `weapons[].damageScale`.

The naive value drifts further from the game's at each level, because:
- The number shown at level 0 can already be rounded, e.g. Muradin's `55` is `55.3` in the formula.
- The scaling shown is rounded too. The game stores `0.04` as `0.0400390625` and `0.045` as `0.044921875`.
- The game rounds to a step at every level, and life regen has an extra rule.

A second naive implementation fixes the scaling. It first rounds the scaling to the step the game stores, e.g. `0.04` to `0.0400390625`, then works the same way:

```text
function naiveAtLevelWithScalingStep(number, scaling, level)
    scaling ← round(scaling × 4096) / 4096   // the scaling as the game stores it
    return number × (1 + scaling)^level
```

This is much closer to the game for tooltips, life, shields, and attack damage, but not for life regen. It can still start from a rounded number at level 0, and it still doesn't round to a step at every level.

Each cell shows the correct value, then the first naive implementation's, then the second's. A naive value that's wrong is in bold:

| Number | Level 1 | Level 10 | Level 20 | Level 30 |
| --- | --- | --- | --- | --- |
| Muradin, health per second (tooltip) | 58 / **57** / **57** | 82 / **81** / **81** | 121 / 121 / 121 | 180 / **178** / **179** |
| Lúcio, Sound Barrier shield (tooltip) | 1548 / 1548 / 1548 | 2203 / 2203 / 2203 | 3263 / **3260** / 3263 | 4831 / **4826** / **4832** |
| Falstad, Hinterland Blast (tooltip) | 498 / 498 / 498 | 756 / **755** / 756 | 1204 / **1202** / 1204 | 1917 / **1911** / 1917 |
| Muradin, life | 2876 / 2876 / 2876 | 4095 / **4093** / 4095 | 6064 / **6059** / 6064 | 8979 / **8968** / 8979 |
| The Butcher, life | 2251 / 2251 / 2251 | 3343 / **3346** / 3343 | 5188 / **5195** / 5188 | 8050 / **8068** / 8050 |
| Sonya, attack damage | 87.4 / 87.4 / 87.4 | 124.4 / **124.3** / 124.4 | 184.2 / **184.1** / 184.2 | 272.7 / **272.4** / **272.8** |
| Muradin, life regen | 5.99 / 5.99 / 5.99 | 8.51 / **8.53** / **8.53** | 12.58 / **12.62** / **12.63** | 18.61 / **18.69** / **18.71** |
| Ragnaros, Molten Core life regen | -230.89 / **-230.88** / -230.89 | -328.71 / **-328.61** / **-328.74** | -486.74 / **-486.43** / **-486.79** | -720.75 / **-720.03** / **-720.85** |

Across the [sample values](#sample-values-to-check-against) read in game, the two naive implementations get these wrong:

| Sample values | Wrong with the first naive implementation | Wrong with the second naive implementation |
| --- | --- | --- |
| Tooltips | 56 of 95 | 16 of 95 |
| Life | 40 of 49 | 0 of 49 |
| Life regen | 152 of 185 | 167 of 185 |
| Attack damage | 68 of 112 | 4 of 112 |
| Shields | 5 of 7 | 0 of 7 |

## The Formula
A level expression's formula is made of numbers, `scaled(base,scaling)` terms, the operators `+`, `-`, `*`, and `/`, and parentheses, e.g. `(scaled(21,0.0400390625)*2)/0.5`. It has no spaces and no exponent notation, such as `1E-05`. Each operation except the outermost one is in parentheses, and so is a negative number after an operator, e.g. `scaled(5,0.0400390625)-(-3)`. A formula may also start with a minus sign.

HDP's hero and unit data also use `scaledRegen(base,scaling)` terms for regen, e.g. `scaledRegen(0.089111328125,0.0400390625)*16`.

To get the number at a level:
1. Replace each `scaled(base,scaling)` and `scaledRegen(base,scaling)` with its value at the level, using [`scaled()`](#implementations) and [`scaledRegen()`](#other-numbers-that-scale). [How the Game Scales a Number](#how-the-game-scales-a-number) explains how `scaled()` works.
2. Work out the arithmetic with ordinary floating-point numbers (doubles), with the usual operator precedence.
3. Round the result of step 2, the value of the whole formula, to `precision` decimal places. Round it once, at the end, not each `scaled()` or `scaledRegen()` term. A value exactly halfway goes to the even digit, e.g. `16.5` is `16` and `1.875` with a precision of `2` is `1.88`. See [Rounding to the Precision](#rounding-to-the-precision).

Steps 1 and 2 need a parser, code that reads the formula's text and works it out. The [implementations](#implementations) further down cover only `scaled()`, `scaledRegen()`, and step 3, so here is a small parser in pseudocode to use with them:

```text
function evaluate(formula, level)
    position ← 0
    value ← expression()                      // the whole formula

    if position isn't at the end of the formula
        the formula isn't valid               // e.g. a typo or a character the parser doesn't know

    return value

function expression()                         // terms joined by + and -
    value ← term()
    while the next character is + or -
        read the operator
        if it was +: value ← value + term()
        else:        value ← value − term()
    return value

function term()                               // factors joined by * and /
    value ← factor()
    while the next character is * or /
        read the operator
        if it was *: value ← value × factor()
        else:        value ← value / factor()
    return value

function factor()
    if the next character is -
        read it
        return −factor()
    if the next character is (
        read it
        value ← expression()
        read the )
        return value
    if the formula continues with scaled( or scaledRegen(
        read the name and the (
        base ← number()
        read the ,
        scaling ← number()
        read the )
        if the name was scaled: return scaled(base, scaling, level)
        else:                   return scaledRegen(base, scaling, level)
    return number()

function number()                             // an optional minus sign, digits, and a decimal point
    read an optional -, then the digits and decimal point, and return them as a double
```

`evaluate` returns the formula's value unrounded. Round what it returns with [`roundHalfToEven`](#implementations): `roundHalfToEven(evaluate(formula, level), precision)`.

## How the Game Scales a Number
The game stores numbers in fixed point, as a whole number of steps of 1/4096. For `scaled(base,scaling)`:
1. `base` is rounded to the nearest step. A value exactly halfway is rounded away from zero.
2. For each level, the number is multiplied by `1 + scaling` and rounded **down** to a step.

`scaling` is the increase per level as the game stores it, also in steps of 1/4096, e.g. `0.0400390625` is 164/4096, which the data writes as `0.04`. Rounding to a step at every level matters: at level 30, Lúcio's Sound Barrier shield is `4831`. Without rounding down each level it would be `4832`, and with a scaling of exactly `0.04` it would be `4826`, as the [naive implementations](#a-naive-implementation) show.

Working with whole steps gives the game's result exactly, so each implementation below converts to steps, scales with 64-bit integers, and converts back at the end. Multiplying by `1 + scaling` is multiplying by `4096 + scaling steps` and then dividing by 4096. Dividing by 4096 is shifting right by 12 bits, which rounds down, also for negative numbers.

Rounding a negative number down, rather than toward zero, hasn't been confirmed in game for `scaled()`. The only negative readings are of life regen, which has its own rule (see [`scaledRegen()`](#other-numbers-that-scale)).

## Rounding to the Precision
The rounding at the end rounds the exact value of the double to the nearest, and only a value exactly halfway goes to the even digit.

Most languages' round functions don't do exactly this. They either send halves up or away from zero, or multiply by 10<sup>precision</sup> first. Multiplying first can turn a value that is just below halfway into exactly halfway. For example, a double can't hold `2.675` exactly, so it holds a value slightly below it, which rounded to 2 decimal places is `2.67`. But `2.675 * 100` comes out as exactly `267.5`, which rounds to `268`. The `roundHalfToEven` functions below avoid that.

## Implementations
Each implementation has these parts:
- `toSteps`: a number in steps of 1/4096, rounded to the nearest step, halves away from zero.
- `scaled`: the value of `scaled(base,scaling)` at a level.
- `scaledRegen`: the value of `scaledRegen(base,scaling)` at a level, for regen in HDP's hero and unit data (see [Other Numbers That Scale](#other-numbers-that-scale)).
- `roundHalfToEven`: rounds to a number of decimal places, as described above. Its `digits` is the level expression's `precision`, and it's applied once, to the whole formula's result, not to each `scaled()` term. Python doesn't need one, because its built-in `round` already rounds this way, and C# needs one only on .NET 10 and earlier.

Each one ends with an example that works out three numbers at level 30:
- Muradin's health per second, `scaled(55.3,0.0400390625)` with a precision of `0`, is `180`.
- Lúcio's Sound Barrier shield, `scaled(31,0.0400390625)*48` with a precision of `0`, is `4831`.
- Zagara's Hydralisk's life regen, `scaledRegen(-3.125,0.044921875)*16` rounded to 2 decimal places, is `-186.77`.

### Pseudocode
```text
function toSteps(number)
    // the nearest step of 1/4096; halfway goes away from zero
    // (not floor(x + 0.5): with doubles, adding 0.5 can round up a value just below halfway)
    x ← abs(number) × 4096
    steps ← floor(x)

    if x − steps ≥ 0.5
        steps ← steps + 1

    return sign(number) × steps

function scaled(base, scaling, level)
    steps ← toSteps(base)
    multiplier ← 4096 + toSteps(scaling)          // 1 + scaling, in steps

    repeat level times
        steps ← floor(steps × multiplier / 4096)  // with 64-bit integers: (steps × multiplier) >> 12

    return steps / 4096

function scaledRegen(base, scaling, level)        // base: regen per game loop
    steps ← toSteps(base)
    multiplier ← 4096 + toSteps(scaling)

    repeat level times
        perSecond ← floor(steps × 16 × multiplier / 4096)  // back to per second, scaled, rounded down
        steps ← truncate(perSecond / 16)                  // per game loop again, rounded toward zero

    return steps / 4096

function roundHalfToEven(value, digits)
    power ← 10^digits
    x ← value × power, worked out exactly (not rounded to a double)
    rounded ← floor(x)

    if x − rounded > 0.5, or x − rounded = 0.5 and rounded is odd
        rounded ← rounded + 1

    return rounded / power

level ← 30
healthAtLevel ← roundHalfToEven(scaled(55.3, 0.0400390625, level), 0)      // 180
shieldAtLevel ← roundHalfToEven(scaled(31, 0.0400390625, level) × 48, 0)   // 4831
regenAtLevel ← roundHalfToEven(scaledRegen(-3.125, 0.044921875, level) × 16, 2)   // -186.77
```

### C#
```csharp
static long ToSteps(double number) =>
    (long)Math.Round(number * 4096, MidpointRounding.AwayFromZero); // the nearest step, halves away from zero

static double Scaled(double baseValue, double scaling, int level)
{
    long steps = ToSteps(baseValue);
    long multiplier = 4096 + ToSteps(scaling); // 1 + scaling, in steps

    // >> 12 divides by 4096 and rounds down, also for negative values
    for (int i = 0; i < level; i++)
        steps = steps * multiplier >> 12;

    return steps / 4096.0;
}

static double ScaledRegen(double baseValue, double scaling, int level)
{
    long steps = ToSteps(baseValue); // the regen per game loop
    long multiplier = 4096 + ToSteps(scaling);

    // back to per second (* 16), scaled rounding down, then per game loop again (/ 16);
    // integer / rounds toward zero
    for (int i = 0; i < level; i++)
        steps = (steps * 16 * multiplier >> 12) / 16;

    return steps / 4096.0;
}

int level = 30;

double healthAtLevel = Math.Round(Scaled(55.3, 0.0400390625, level), 0, MidpointRounding.ToEven); // 180
double shieldAtLevel = Math.Round(Scaled(31, 0.0400390625, level) * 48, 0, MidpointRounding.ToEven); // 4831
double regenAtLevel = Math.Round(ScaledRegen(-3.125, 0.044921875, level) * 16, 2, MidpointRounding.ToEven); // -186.77
```

`Scaled` and `ScaledRegen` work the same on every .NET version, because they only use integers. Only the rounding at the end depends on the version:
- **.NET 11:** `Math.Round(value, precision, MidpointRounding.ToEven)` rounds the exact value, so the example above is all that's needed.
- **.NET 10 and earlier:** `Math.Round` multiplies by 10<sup>precision</sup> first, so `Math.Round(2.675, 2, MidpointRounding.ToEven)` is `2.68` there and `2.67` on .NET 11. To get .NET 11's result, use `RoundHalfToEven` below in place of `Math.Round`.

```csharp
static double RoundHalfToEven(double value, int digits)
{
    double power = 1;
    for (int i = 0; i < digits; i++)
        power *= 10;

    double x = value * power;
    double error = Math.FusedMultiplyAdd(value, power, -x); // value * power - x, exactly
    double rounded = Math.Floor(x);
    double fraction = (x - rounded) - 0.5;

    if (fraction > 0 || (fraction == 0 && (error > 0 || (error == 0 && rounded % 2 != 0))))
        rounded += 1;

    return rounded / power;
}
```

`RoundHalfToEven` works on any .NET version since .NET Core 3.0. On .NET 11 it gives the same results as `Math.Round`, so it isn't needed there, but it does no harm.

The two ways of rounding give the same answer for any value made only of whole steps, such as `scaled(31,0.0400390625)*48`, because such a value is exact in a double. They can differ only when the formula's arithmetic gives a value that isn't a whole step, such as multiplying by `0.0332` in Xal'atath's formula in the samples below, and that value lands very close to halfway at the precision. That's rare.

### TypeScript / JavaScript
For JavaScript, remove the type annotations.

```typescript
function toSteps(number: number): number {
  // the nearest step, halves away from zero; Math.round sends halves up, so round the size and put the sign back
  return Math.sign(number) * Math.round(Math.abs(number) * 4096);
}

function scaled(base: number, scaling: number, level: number): number {
  let steps = toSteps(base);
  const multiplier = 4096 + toSteps(scaling); // 1 + scaling, in steps

  // not >> 12: JavaScript's >> works on 32-bit integers
  for (let i = 0; i < level; i++)
    steps = Math.floor((steps * multiplier) / 4096);

  return steps / 4096;
}

function scaledRegen(base: number, scaling: number, level: number): number {
  let steps = toSteps(base); // the regen per game loop
  const multiplier = 4096 + toSteps(scaling);

  // back to per second (* 16), scaled rounding down, then per game loop again (/ 16) rounding toward zero
  for (let i = 0; i < level; i++)
    steps = Math.trunc(Math.floor((steps * 16 * multiplier) / 4096) / 16);

  return steps / 4096;
}

function roundHalfToEven(value: number, digits: number): number {
  // only a multiple of 1/2^(digits+1) can be exactly halfway, and for those, value * 10^digits is exact
  if (Number.isInteger(value * 2 ** (digits + 1))) {
    const power = 10 ** digits;
    const x = value * power;
    const rounded = Math.round(x); // halves go up

    return (x - Math.floor(x) === 0.5 && rounded % 2 !== 0 ? rounded - 1 : rounded) / power;
  }

  // anything else isn't halfway, and toFixed rounds the exact value to the nearest
  return Number(value.toFixed(digits));
}

const level = 30;

const healthAtLevel = roundHalfToEven(scaled(55.3, 0.0400390625, level), 0); // 180
const shieldAtLevel = roundHalfToEven(scaled(31, 0.0400390625, level) * 48, 0); // 4831
const regenAtLevel = roundHalfToEven(scaledRegen(-3.125, 0.044921875, level) * 16, 2); // -186.77
```

### PHP
```php
<?php

function toSteps(float $number): int
{
    // the nearest step, halves away from zero; not round(), which can round up a value just below halfway
    $x = abs($number) * 4096;
    $steps = (int) floor($x);

    if ($x - $steps >= 0.5) {
        $steps += 1;
    }

    return $number < 0 ? -$steps : $steps;
}

function scaled(float $base, float $scaling, int $level): float
{
    $steps = toSteps($base);
    $multiplier = 4096 + toSteps($scaling); // 1 + scaling, in steps

    // >> 12 divides by 4096 and rounds down, also for negative values
    for ($i = 0; $i < $level; $i++) {
        $steps = $steps * $multiplier >> 12;
    }

    return $steps / 4096;
}

function scaledRegen(float $base, float $scaling, int $level): float
{
    $steps = toSteps($base); // the regen per game loop
    $multiplier = 4096 + toSteps($scaling);

    // back to per second (* 16), scaled rounding down, then per game loop again (/ 16);
    // intdiv rounds toward zero
    for ($i = 0; $i < $level; $i++) {
        $steps = intdiv($steps * 16 * $multiplier >> 12, 16);
    }

    return $steps / 4096;
}

// $a * $b - $product, exactly (Dekker's TwoProduct; PHP has no fma)
function twoProductError(float $a, float $b, float $product): float
{
    $split = 134217729.0; // 2^27 + 1

    $c = $split * $a;
    $aHigh = $c - ($c - $a);
    $aLow = $a - $aHigh;

    $c = $split * $b;
    $bHigh = $c - ($c - $b);
    $bLow = $b - $bHigh;

    return (($aHigh * $bHigh - $product) + $aHigh * $bLow + $aLow * $bHigh) + $aLow * $bLow;
}

function roundHalfToEven(float $value, int $digits): float
{
    $power = 10.0 ** $digits;
    $x = $value * $power;
    $error = twoProductError($value, $power, $x); // $value * $power - $x, exactly
    $rounded = floor($x);
    $fraction = ($x - $rounded) - 0.5;

    if ($fraction > 0 || ($fraction == 0 && ($error > 0 || ($error == 0 && fmod($rounded, 2) != 0)))) {
        $rounded += 1;
    }

    return $rounded / $power;
}

$level = 30;

$healthAtLevel = roundHalfToEven(scaled(55.3, 0.0400390625, $level), 0); // 180
$shieldAtLevel = roundHalfToEven(scaled(31, 0.0400390625, $level) * 48, 0); // 4831
$regenAtLevel = roundHalfToEven(scaledRegen(-3.125, 0.044921875, $level) * 16, 2); // -186.77
```

PHP's `round()` isn't used because it can treat a value that is just below halfway as halfway:
- `round($value, $digits, PHP_ROUND_HALF_EVEN)` does this on every version tested (8.3 and 8.5). For example, `round(2.675, 2, PHP_ROUND_HALF_EVEN)` is `2.68`, not `2.67`.
- `round($value)`, with no digits, does it on PHP 8.3, where `round(2.4999999999999996)` is `3`. PHP 8.5 gives `2`.

### C++
Shifting a negative number right rounds down on every major compiler, and C++20 requires it.

```cpp
#include <cmath>
#include <cstdint>
#include <cstdio>

std::int64_t toSteps(double number)
{
    return std::llround(number * 4096); // the nearest step, halves away from zero
}

double scaled(double base, double scaling, int level)
{
    std::int64_t steps = toSteps(base);
    std::int64_t multiplier = 4096 + toSteps(scaling); // 1 + scaling, in steps

    // >> 12 divides by 4096 and rounds down, also for negative values
    for (int i = 0; i < level; i++)
        steps = steps * multiplier >> 12;

    return steps / 4096.0;
}

double scaledRegen(double base, double scaling, int level)
{
    std::int64_t steps = toSteps(base); // the regen per game loop
    std::int64_t multiplier = 4096 + toSteps(scaling);

    // back to per second (* 16), scaled rounding down, then per game loop again (/ 16);
    // integer / rounds toward zero
    for (int i = 0; i < level; i++)
        steps = (steps * 16 * multiplier >> 12) / 16;

    return steps / 4096.0;
}

double roundHalfToEven(double value, int digits)
{
    double power = 1;
    for (int i = 0; i < digits; i++)
        power *= 10;

    double x = value * power;
    double error = std::fma(value, power, -x); // value * power - x, exactly
    double rounded = std::floor(x);
    double fraction = (x - rounded) - 0.5;

    if (fraction > 0 || (fraction == 0 && (error > 0 || (error == 0 && std::fmod(rounded, 2) != 0))))
        rounded += 1;

    return rounded / power;
}

int main()
{
    int level = 30;

    double healthAtLevel = roundHalfToEven(scaled(55.3, 0.0400390625, level), 0); // 180
    double shieldAtLevel = roundHalfToEven(scaled(31, 0.0400390625, level) * 48, 0); // 4831
    double regenAtLevel = roundHalfToEven(scaledRegen(-3.125, 0.044921875, level) * 16, 2); // -186.77

    std::printf("%g %g %g\n", healthAtLevel, shieldAtLevel, regenAtLevel);
}
```

### Python
Python's `round(value, precision)` already rounds the exact value with halves to even, so it needs no helper. Its `round` can't be used for `to_steps`, though, because that needs halves away from zero.

```python
import math


def to_steps(number: float) -> int:
    # the nearest step, halves away from zero
    x = abs(number) * 4096
    steps = math.floor(x)
    if x - steps >= 0.5:
        steps += 1
    return -steps if number < 0 else steps


def scaled(base: float, scaling: float, level: int) -> float:
    steps = to_steps(base)
    multiplier = 4096 + to_steps(scaling)  # 1 + scaling, in steps

    # >> 12 divides by 4096 and rounds down, also for negative values
    for _ in range(level):
        steps = steps * multiplier >> 12

    return steps / 4096


def scaled_regen(base: float, scaling: float, level: int) -> float:
    steps = to_steps(base)  # the regen per game loop
    multiplier = 4096 + to_steps(scaling)

    # back to per second (* 16), scaled rounding down, then per game loop again (/ 16) rounding toward zero;
    # not // 16, which rounds down, so divide the size and put the sign back
    for _ in range(level):
        per_second = steps * 16 * multiplier >> 12
        steps = -(-per_second // 16) if per_second < 0 else per_second // 16

    return steps / 4096


level = 30

health_at_level = round(scaled(55.3, 0.0400390625, level), 0)  # 180.0
shield_at_level = round(scaled(31, 0.0400390625, level) * 48, 0)  # 4831.0
regen_at_level = round(scaled_regen(-3.125, 0.044921875, level) * 16, 2)  # -186.77
```

### Rust
```rust
fn to_steps(number: f64) -> i64 {
    (number * 4096.0).round() as i64 // the nearest step, halves away from zero
}

fn scaled(base: f64, scaling: f64, level: u32) -> f64 {
    let mut steps = to_steps(base);
    let multiplier = 4096 + to_steps(scaling); // 1 + scaling, in steps

    // >> 12 divides by 4096 and rounds down, also for negative values
    for _ in 0..level {
        steps = steps * multiplier >> 12;
    }

    steps as f64 / 4096.0
}

fn scaled_regen(base: f64, scaling: f64, level: u32) -> f64 {
    let mut steps = to_steps(base); // the regen per game loop
    let multiplier = 4096 + to_steps(scaling);

    // back to per second (* 16), scaled rounding down, then per game loop again (/ 16);
    // integer / rounds toward zero
    for _ in 0..level {
        steps = (steps * 16 * multiplier >> 12) / 16;
    }

    steps as f64 / 4096.0
}

fn round_half_to_even(value: f64, digits: u32) -> f64 {
    let power = 10f64.powi(digits as i32);
    let x = value * power;
    let error = value.mul_add(power, -x); // value * power - x, exactly
    let mut rounded = x.floor();
    let fraction = (x - rounded) - 0.5;

    if fraction > 0.0 || (fraction == 0.0 && (error > 0.0 || (error == 0.0 && rounded % 2.0 != 0.0))) {
        rounded += 1.0;
    }

    rounded / power
}

fn main() {
    let level = 30;

    let health_at_level = round_half_to_even(scaled(55.3, 0.0400390625, level), 0); // 180
    let shield_at_level = round_half_to_even(scaled(31.0, 0.0400390625, level) * 48.0, 0); // 4831
    let regen_at_level = round_half_to_even(scaled_regen(-3.125, 0.044921875, level) * 16.0, 2); // -186.77

    println!("{health_at_level} {shield_at_level} {regen_at_level}");
}
```

## Other Numbers That Scale
The hero and unit data have other numbers with a scaling, such as life and attack damage. Most are scaled the same way, with `scaled()`, but life regen and shield regen are scaled with `scaledRegen()` instead, as described below. Each is shown rounded its own way.

| Number | Shown as | Formula in the hero and unit data |
| --- | --- | --- |
| Life | `scaled(life, scaling, level)` rounded up. | `life.amountFormula` |
| Life regen | Its formula rounded to 2 decimal places. | `life.regenRateFormula`, with `scaledRegen()` |
| Shields | `scaled(shields, scaling, level)` rounded down. | `shield.amountFormula` |
| Shield regen | Assumed to be the same as life regen, but not confirmed in game. | `shield.regenRateFormula`, with `scaledRegen()` |
| Attack damage | `scaled(damage, scaling, level)` rounded to 1 decimal place. | `weapons[].damageFormula` |

In HDP's hero data and unit data, each **Number** in the table above that scales has a formula property next to it, in the same form as a level expression's formula. For example, `life.amount` has `life.amountFormula`, and `weapons[].damage` has `weapons[].damageFormula`. In the hero data, hero units such as Alexstrasza's dragon form, under `heroUnits`, have them too.

Here are Abathur's life and weapon in the hero data:

```jsonc
"life": {
  "amount": 685,                                                       // life at level 0
  "scale": 0.04,                                                       // its scaling, as the data writes it
  "amountFormula": "scaled(685,0.0400390625)",                         // its formula
  "regenRate": 1.4257,                                                 // life regen per second at level 0
  "regenScale": 0.04,                                                  // its scaling, as the data writes it
  "regenRateFormula": "scaledRegen(0.089111328125,0.0400390625)*16"    // its formula: regen per game loop, times 16
},
"weapons": [
  {
    "nameId": "HeroAbathur",
    ...
    "damage": 26,                                 // attack damage at level 0
    "damageScale": 0.04,                          // its scaling, as the data writes it
    "damageFormula": "scaled(26,0.0400390625)"    // its formula
  }
]
```

To get one of these numbers at a level, give its formula to the parser in [The Formula](#the-formula), then round the result as the table above says, e.g. life rounded up. The formulas are ready to use as they are: their scalings are already the steps the game stores, e.g. `0.0400390625` rather than `0.04`, and each `regenRateFormula`, in `life` and in `shield`, already has the regen per game loop worked out, with `*16` turning it back into regen per second.

Regen is scaled with `scaledRegen(base,scaling)` rather than `scaled()`. Regen is stored per game loop, and there are 16 game loops a second, so `base` is the regen per game loop: the regen per second rounded to the nearest step, then divided by 16 and rounded toward zero. At each level, `scaledRegen()` turns the regen per game loop back into regen per second (times 16), scales it and rounds it down to a step, then divides it by 16, rounding toward zero again. Each of the [implementations](#implementations) has a `scaledRegen` that does this.

For a positive regen, this gives the same as `scaled()`. For a negative regen, the two roundings go in opposite directions, which `scaled()` can't express. The parser in [The Formula](#the-formula) already handles this: it reads a `scaledRegen(base,scaling)` term just like a `scaled(base,scaling)` term, but works it out with `scaledRegen()`.

How a value exactly halfway is rounded:
- **Life regen:** it goes to the even digit, as in [The Formula](#the-formula). Lúcio's life regen at level 30, `9.625`, is shown `9.62`, and the [negative life regen](#negative-life-regen) readings exactly halfway go to the even digit too.
- **Attack damage:** not known. None of the readings lands exactly halfway at 1 decimal place, so it could go to the even digit or away from zero.
- **Life and shields:** don't matter, because they're always rounded up or down.

## Sample Values to Check Against
Below are numbers read in game on builds **98785** and **98858**. They show what a correct implementation must give, even if the data changes in a future patch. The scaling columns are as the data writes them; `toSteps` rounds them to the step the game stores, e.g. `0.045` is stored as `0.044921875`.

### Tooltips
Each formula is worked out at the level, then rounded to the precision, as described in [The Formula](#the-formula). Every precision here is `0`, so each tooltip is rounded to a whole number.

| Tooltip | `formula` | `precision` | Level: shown in game |
| --- | --- | --- | --- |
| D.Va, Self-Destruct max damage | `scaled(1100,0.0400390625)` | 0 | **1:** 1144, **5:** 1339, **10:** 1629, **15:** 1982, **20:** 2412, **25:** 2935, **30:** 3572 |
| Falstad, Hinterland Blast | `scaled(475,0.047607421875)` | 0 | **1:** 498, **5:** 599, **10:** 756, **15:** 954, **20:** 1204, **25:** 1519, **30:** 1917 |
| Gul'dan, Corruption | `scaled(34,0.044921875)*6` | 0 | **1:** 213, **5:** 254, **10:** 317, **15:** 394, **20:** 491, **25:** 612, **30:** 762 |
| Kel'Thuzad, Shadow Fissure | `scaled(320,0.02490234375)` | 0 | **1:** 328, **5:** 362, **10:** 409, **15:** 463, **20:** 523, **25:** 592, **30:** 669 |
| Lúcio, Sound Barrier shield | `scaled(31,0.0400390625)*48` | 0 | **1:** 1548, **5:** 1811, **10:** 2203, **15:** 2681, **16:** 2789, **20:** 3263, **25:** 3970, **28:** 4467, **30:** 4831 |
| Muradin, Avatar health | `scaled(1000,0.0400390625)` | 0 | **1:** 1040, **5:** 1217, **10:** 1481, **15:** 1802, **20:** 2193, **25:** 2668, **30:** 3247 |
| Murky, ...And a Shark Too! (%) | `scaled(137,0.0400390625)*100` | 0 | **1:** 14249, **5:** 16671, **10:** 20287, **15:** 24687, **20:** 30041, **21:** 31243, **22:** 32494, **23:** 33795, **24:** 35149, **25:** 36556, **26:** 38020, **30:** 44484 |
| Ragnaros, Molten Core health | `scaled(5000,0.0400390625)` | 0 | **1:** 5200, **5:** 6084, **10:** 7404, **15:** 9010, **20:** 10964, **25:** 13342, **30:** 16235 |
| Xal'atath, Void Eruption explosion | `scaled(320,0.0400390625)+(scaled(320,0.0400390625)*(0.0332*33))` | 0 | **0:** 671, **1:** 697, **5:** 816, **10:** 993, **15:** 1208, **20:** 1470, **22:** 1591, **24:** 1720, **25:** 1789, **27:** 1936, **29:** 2094, **30:** 2177 |
| Yrel, Righteous Hammer uncharged | `scaled(140,0.0400390625)*(1+(-0.7))` | 0 | **1:** 44, **5:** 51, **8:** 57, **10:** 62, **15:** 76, **19:** 89, **20:** 92, **22:** 100, **24:** 108, **25:** 112, **30:** 136 |
| Yrel, Vindication uncharged | `scaled(160,0.0400390625)*(1+(-0.7))` | 0 | **1:** 50, **5:** 58, **10:** 71, **15:** 86, **17:** 94, **18:** 97, **20:** 105, **25:** 128, **30:** 156 |

### Hero Life and Life Regen
Life is `scaled(life, scaling, level)` rounded up to a whole number, and life regen is `scaledRegen(base, scaling, level) × 16` rounded to 2 decimal places, with `base` worked out from the regen per second as in [Other Numbers That Scale](#other-numbers-that-scale). The hero data's `life.amountFormula` and `life.regenRateFormula` give the same values.

| Hero | Life at level 0 | Life scaling | Level 1 | Level 5 | Level 10 | Level 15 | Level 20 | Level 25 | Level 30 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Abathur | 685 | 0.04 | 713 | 834 | 1015 | 1235 | 1503 | 1828 | 2225 |
| Alexstrasza | 1780 | 0.04 | 1852 | 2167 | 2636 | 3208 | 3904 | 4750 | 5780 |
| Arthas | 2750 | 0.04 | 2861 | 3347 | 4073 | 4956 | 6031 | 7338 | 8930 |
| The Butcher | 2154 | 0.045 | 2251 | 2684 | 3343 | 4164 | 5188 | 6462 | 8050 |
| Cho | 2950 | 0.045 | 3083 | 3675 | 4578 | 5703 | 7104 | 8850 | 11024 |
| Lúcio | 1442 | 0.04 | 1500 | 1755 | 2136 | 2599 | 3162 | 3848 | 4683 |
| Muradin | 2765 | 0.04 | 2876 | 3365 | 4095 | 4983 | 6064 | 7378 | 8979 |

| Hero | Life regen per second at level 0 | Regen scaling | Level 1 | Level 5 | Level 10 | Level 15 | Level 20 | Level 25 | Level 30 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Abathur | 1.4257 | 0.04 | 1.48 | 1.73 | 2.09 | 2.54 | 3.09 | 3.74 | 4.54 |
| Alexstrasza | 9.2705 | 0.04 | 9.64 | 11.27 | 13.70 | 16.66 | 20.27 | 24.65 | 29.98 |
| Arthas | 5.7304 | 0.04 | 5.96 | 6.96 | 8.47 | 10.29 | 12.52 | 15.22 | 18.52 |
| The Butcher | 4.4882 | 0.045 | 4.69 | 5.58 | 6.95 | 8.64 | 10.76 | 13.39 | 16.68 |
| Cho | 6.1445 | 0.045 | 6.42 | 7.64 | 9.51 | 11.84 | 14.74 | 18.36 | 22.86 |
| Diablo | 5.8853 | 0.04 | 6.12 | 7.15 | 8.69 | 10.57 | 12.85 | 15.63 | 19.01 |
| Gazlowe | 4.94 | 0.04 | 5.13 | 6.00 | 7.29 | 8.85 | 10.77 | 13.09 | 15.92 |
| Lúcio | 3 | 0.04 | 3.12 | 3.64 | 4.41 | 5.36 | 6.51 | 7.92 | 9.62 |
| Muradin | 5.7617 | 0.04 | 5.99 | 7.00 | 8.51 | 10.34 | 12.58 | 15.30 | 18.61 |

### Negative Life Regen
Units that lose life over time have a negative life regen. It's worked out with `scaledRegen()` too, rounded to 2 decimal places, and shown in game with a minus sign. Some units' regen is worked out in the data as the unit's life divided by how long it lasts, e.g. `-225 / 17` for Abathur's locust; the decimal next to it gives the same steps. The unit data's `life.regenRateFormula`, with [`scaledRegen()`](#other-numbers-that-scale), gives the same values.

| Unit | Life regen per second at level 0 | Regen scaling | Level 1 | Level 5 | Level 10 | Level 15 | Level 20 | Level 25 | Level 30 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Abathur, Locust | `-225 / 17` (`-13.2353`) | 0.04 | -13.76 | -16.09 | -19.58 | -23.81 | -28.97 | -35.24 | -42.88 |
| Abathur, Locust (Bombard Strain) | `-7.9421` | 0.04 | *-8.26* | *-9.66* | *-11.75* | -14.29 | -17.38 | -21.14 | -25.71 |
| Anub'arak, Beetle | `-28.5` | 0.04 | -29.64 | -34.67 | -42.18 | -51.32 | -62.44 | -75.98 | -92.45 |
| Arthas, Ghoul | `-60` | 0.04 | *-62.40* | *-73.00* | -88.83 | -108.08 | -131.52 | -160.04 | -194.74 |
| Azmodan, Demon Grunt | `-37.5` | 0.04 | *-39.00* | *-45.62* | -55.51 | -67.54 | -82.18 | -99.99 | -121.66 |
| Azmodan, Demon Lieutenant | `-28.238` | 0.04 | -29.36 | -34.35 | -41.79 | -50.85 | -61.87 | -75.27 | -91.59 |
| Azmodan, Demon Warrior | `-25.5881` | 0.04 | -26.61 | -31.12 | -37.87 | -46.07 | -56.05 | -68.20 | -82.99 |
| Gazlowe, Rock-It! Turret | `-30` | 0.05 | -31.50 | -38.29 | -48.86 | -62.37 | -79.62 | -101.63 | -129.73 |
| Jaina, Water Elemental | `-29.9375` | 0.04 | *-31.13* | *-36.42* | -44.31 | -53.91 | -65.59 | -79.81 | -97.11 |
| Kerrigan, Ultralisk | `-45` | 0.04 | *-46.80* | *-54.75* | -66.61 | -81.05 | -98.62 | -120.00 | -146.02 |
| Malfurion, Treant | `-50` | 0.04 | -52.00 | -60.84 | -74.02 | -90.06 | -109.59 | -133.35 | -162.26 |
| Nazeebo, Gargantuan | `-68.9653` | 0.04 | *-71.72* | *-83.91* | -102.11 | -124.24 | -151.18 | -183.96 | -223.85 |
| Nazeebo, Zombie (Dead Rush) | `-100` | 0.04 | *-104.00* | *-121.68* | -148.07 | -180.17 | -219.23 | -266.78 | -324.62 |
| Ragnaros, Molten Core | `-222` | 0.04 | -230.89 | -270.14 | -328.71 | -400.00 | -486.74 | -592.30 | -720.75 |
| Tychus, Laser Drill | `-60` | 0.04 | *-62.40* | *-73.00* | -88.83 | -108.08 | -131.52 | -160.04 | -194.74 |
| Xal'atath, Void Convergence portal | `-75` | 0.04 | *-78.00* | *-91.25* | -111.04 | -135.11 | -164.40 | -200.05 | -243.42 |
| Xal'atath, Void Minion | `-33.3333` | 0.04 | *-34.66* | *-40.55* | -49.34 | -60.02 | -73.03 | -88.86 | -108.12 |
| Zagara, Creep Tumor | `-1` | 0.04 | -1.04 | -1.21 | -1.46 | -1.76 | -2.14 | -2.59 | -3.13 |
| Zagara, Hydralisk | `-500 / 10` (`-50`) | 0.045 | -52.25 | -62.28 | -77.57 | -96.63 | -120.36 | -149.93 | -186.77 |
| Zagara, Mutalisk | `-450 / 42` (`-10.7143`) | 0.045 | *-11.19* | *-13.33* | *-16.60* | *-20.66* | -25.73 | -32.05 | -39.92 |
| Zagara, Roach | `-360 / 10` (`-36`) | 0.04 | -37.44 | -43.80 | -53.29 | -64.84 | -78.89 | -96.00 | -116.81 |

Also read in game, at other levels: Ragnaros' Molten Core at levels 2, 3, and 4, `-240.13`, `-249.74`, and `-259.74`; Zagara's Hydralisk at levels 2, 3, and 4, `-54.59`, `-57.04`, and `-59.60`; Abathur's Locust at level 21, `-30.12`.

Three readings are exactly halfway at 2 decimal places: Abathur's Locust at level 21 (`-30.125`, shown `-30.12`), Azmodan's Demon Warrior at level 5 (`-31.125`, shown `-31.12`), and Nazeebo's Zombie (Dead Rush) at level 30 (`-324.625`, shown `-324.62`). Each goes to the even digit, so a negative regen exactly halfway goes to the even digit too.

Values in italics were worked out with `scaledRegen()`, not read in game, because the unit comes from a talent that isn't available yet at that level:
- **Level 7:** Nazeebo's Zombie (Dead Rush) and Xal'atath's Void Minion.
- **Level 10:** Arthas' Ghoul, Azmodan's Demon Grunt, Jaina's Water Elemental, Kerrigan's Ultralisk, Nazeebo's Gargantuan, Tychus' Laser Drill, and Xal'atath's Void Convergence portal.
- **Level 13:** Abathur's Locust (Bombard Strain).
- **Level 16:** Zagara's Mutalisk.

### Attack Damage and Shields
Attack damage is `scaled(damage, scaling, level)` rounded to 1 decimal place, and shields are `scaled(shields, scaling, level)` rounded down to a whole number. The hero data's `weapons[].damageFormula` and `shield.amountFormula` give the same values.

| Hero | Attack damage at level 0 | Damage scaling | Level 1 | Level 5 | Level 10 | Level 15 | Level 20 | Level 25 | Level 30 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Abathur | 26 | 0.04 | 27.0 | 31.6 | 38.5 | 46.8 | 57.0 | 69.4 | 84.4 |
| Alarak | 160 | 0.04 | 166.4 | 194.7 | 236.9 | 288.3 | 350.8 | 426.9 | 519.5 |
| Arthas | 95 | 0.04 | 98.8 | 115.6 | 140.7 | 171.2 | 208.3 | 253.5 | 308.5 |
| Cho | 130 | 0.045 | 135.8 | 161.9 | 201.7 | 251.3 | 313.1 | 390.0 | 485.8 |
| Chromie | 82 | 0.04 | 85.3 | 99.8 | 121.4 | 147.8 | 179.8 | 218.8 | 266.3 |
| Fenix | 83 | 0.04 | 86.3 | 101.0 | 122.9 | 149.6 | 182.0 | 221.5 | 269.5 |
| Hanzo | 198 | 0.04 | 205.9 | 240.9 | 293.2 | 356.8 | 434.2 | 528.3 | 642.9 |
| Mephisto | 66 | 0.04 | 68.6 | 80.3 | 97.7 | 118.9 | 144.7 | 176.1 | 214.3 |
| Probius | 33 | 0.04 | 34.3 | 40.2 | 48.9 | 59.5 | 72.4 | 88.1 | 107.1 |
| Ragnaros | 180 | 0.04 | 187.2 | 219.0 | 266.5 | 324.4 | 394.7 | 480.3 | 584.5 |
| Sonya | 84 | 0.04 | 87.4 | 102.2 | 124.4 | 151.4 | 184.2 | 224.1 | 272.7 |
| Tassadar | 14 | 0.04 | 14.6 | 17.0 | 20.7 | 25.2 | 30.7 | 37.4 | 45.5 |
| Tychus | 50 | 0.04 | 52.0 | 60.8 | 74.0 | 90.1 | 109.6 | 133.4 | 162.3 |
| Uther | 75 | 0.04 | 78.0 | 91.3 | 111.1 | 135.1 | 164.5 | 200.1 | 243.5 |
| Valla | 70 | 0.04 | 72.8 | 85.2 | 103.7 | 126.1 | 153.5 | 186.8 | 227.3 |
| Zagara | 83 | 0.04 | 86.3 | 101.0 | 122.9 | 149.6 | 182.0 | 221.5 | 269.5 |

Also read in game, at other levels: Chromie at level 28, `246.1`; Tassadar at level 26, `38.8`; Uther at level 29, `234.1`.

| Hero | Shields at level 0 | Shield scaling | Level 1 | Level 5 | Level 10 | Level 15 | Level 20 | Level 25 | Level 30 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Fenix | 760 | 0.04 | 790 | 924 | 1125 | 1369 | 1666 | 2027 | 2467 |

### If a Value Is Off
These are the usual mistakes, and a sample each one gets wrong:

| Mistake | Sample | Correct | With the mistake |
| --- | --- | --- | --- |
| Using a scaling as written, e.g. `0.045`, without rounding it to a step (`0.044921875`) | The Butcher, life, level 30 | 8050 | 8068 |
| Rounding to the nearest step at each level instead of down | Lúcio, Sound Barrier shield, level 30 | 4831 | 4832 |
| Not rounding to a step at each level, e.g. `base × (1 + scaling)`<sup>`level`</sup> | Probius, attack damage, level 30 | 107.1 | 107.2 |
| Scaling the life regen per second, instead of per game loop (divided by 16 before scaling) | Lúcio, life regen, level 30 | 9.62 | 9.74 |
| Rounding the life regen per game loop to the nearest step instead of toward zero | Diablo, life regen, level 10 | 8.69 | 8.70 |
| Rounding a negative life regen down at each level, as `scaled()` does | Zagara, Hydralisk, life regen, level 30 | -186.77 | -186.96 |
