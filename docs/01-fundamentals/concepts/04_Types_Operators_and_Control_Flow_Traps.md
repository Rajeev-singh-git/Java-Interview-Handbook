# 🧪 Types, Operators & Control Flow — The Traps

**Level:** 🟢→🟡 Core to Intermediate · **Why this chapter exists:** chapters 01–03 cover declarations, arrays and variables. They do not cover conversions, wrappers, operators, floating point or control flow, and these are exactly where "simple" interview snippets hide traps. Every output below was **run on JDK 21**.

## Table of Contents

1. [Java is always pass-by-value](#1-java-is-always-pass-by-value)
2. [Conversions and promotion](#2-conversions-and-promotion)
3. [Overflow, division and modulo](#3-overflow-division-and-modulo)
4. [Floating point](#4-floating-point)
5. [Wrappers, autoboxing and the Integer cache](#5-wrappers-autoboxing-and-the-integer-cache)
6. [Operators](#6-operators)
7. [Control flow and `switch`](#7-control-flow-and-switch)
8. [Overload resolution](#8-overload-resolution)
9. [The arrays toolkit](#9-the-arrays-toolkit)
10. [Characters and Unicode](#10-characters-and-unicode)
11. [Modern basics](#11-modern-basics)
12. [Self-test](#12-self-test)

---

## 1. Java is always pass-by-value

A method receives a **copy** of each argument. For an object, the copy is a copy of the **reference**, not of the object.

```java
static void change(int x, int[] arr, StringBuilder sb, String s) {
    x = 99;                 // changes the local copy only
    arr[0] = 99;            // follows the copied reference → changes the real array
    sb.append("!");         // same: mutates the real object
    s = s + "!";            // creates a new String; local reference only
    arr = new int[]{7};     // reassigns the local copy only
}
// caller: x=1, arr={1}, sb="sb", s="s"   →   1  99  sb!  s
```

You also cannot write a working `swap(Integer a, Integer b)`: it swaps two local copies, and the caller still sees `1 2`.

> 💡 **Takeaway:** you can **mutate** an object through a copied reference, but you can never **re-point** the caller's variable.

---

## 2. Conversions and promotion

- **Widening** (`byte → short → int → long → float → double`, `char → int`) is implicit.
- **Narrowing** needs a cast and can lose data.
- In arithmetic, `byte`, `short` and `char` are **promoted to `int`** first; if any operand is `long`/`float`/`double`, the result takes the widest type.

```java
byte b = 10;
b += 5;                    // ✅ 15 — compound assignment has a hidden cast: b = (byte)(b + 5)
b = (byte)(b + 5);         // the explicit form; plain  b = b + 5  does NOT compile (int → byte)

byte b2 = 127; b2 += 1;    // -128   (wraps silently)

char c = 'a';
c += 1;                    // 'b'
System.out.println(c + " " + (c + 1) + " " + (char)(c + 1));   // b 99 c

(int) 3.99                 // 3     (truncates toward zero)
(int) -3.99                // -3
(int) 3_000_000_000L       // -1294967296
(byte) 200                 // -56

long big  = Integer.MAX_VALUE + 1;    // -2147483648 ← the addition happened in int, then widened
long big2 = Integer.MAX_VALUE + 1L;   //  2147483648
```

> 💡 **Takeaway:** the expression's type is decided **before** the assignment. `long x = int * int` still overflows as `int`.

---

## 3. Overflow, division and modulo

```java
Integer.MAX_VALUE + 1            // -2147483648     (no exception!)
Math.abs(Integer.MIN_VALUE)      // -2147483648     (still negative)
Math.addExact(Integer.MAX_VALUE, 1)   // ArithmeticException: integer overflow

 5 / 2      // 2        integer division truncates toward zero
-5 / 2      // -2
-5 % 3      // -2       the sign follows the dividend
Math.floorMod(-5, 3)    // 1       what you usually want for "wrap around" indexing
 5 / 2.0    // 2.5
```

Use `Math.addExact`, `multiplyExact`, `toIntExact` when overflow would be a bug (money, sizes, IDs).

> 💡 **Takeaway:** integer overflow is silent. In index math, prefer `floorMod`; and `Math.abs` is not guaranteed non-negative.

---

## 4. Floating point

```java
0.1 + 0.2                // 0.30000000000000004
0.1 + 0.2 == 0.3         // false
0.1f + 0.2f == 0.3f      // true   ← rounding luck; never rely on either result
Double.NaN == Double.NaN // false  (use Double.isNaN)
1 / 0                    // ArithmeticException: / by zero      (int)
1 / 0.0                  // Infinity                            (double)
0.0 == -0.0              // true
Double.valueOf(0.0).equals(-0.0)   // false  (equals compares bits)
```

- `double` is binary: most decimal fractions (like 0.1) are **not exactly representable**.
- **Compare with a tolerance** (`Math.abs(a - b) < 1e-9`), or use `BigDecimal` for money.

```java
new BigDecimal(0.1)                              // 0.1000000000000000055511151231257827021181583404541015625
new BigDecimal("0.1").add(new BigDecimal("0.2")) // 0.3   ← always build from a String, not a double
```

> 💡 **Takeaway:** never use `==` on floating-point results; never use `double` for currency; build `BigDecimal` from a `String`.

---

## 5. Wrappers, autoboxing and the Integer cache

Autoboxing turns `int` into `Integer` via `Integer.valueOf`, and unboxing calls `intValue()`.

```java
Integer a1 = 127, a2 = 127, a3 = 128, a4 = 128;
a1 == a2        // true    ← valueOf caches -128..127
a3 == a4        // false   ← two different objects
a3.equals(a4)   // true

new Integer(5) == new Integer(5)   // false (and the constructor is deprecated for removal)

Long L = 127L;
L.equals(127)    // false  ← 127 is an Integer; equals checks the type too
L.equals(127L)   // true
```

**Unboxing `null` throws `NullPointerException`**, including in less obvious places:

```java
Integer nul = null;
int v = nul;                        // NPE

Integer nn = null;
Integer r = false ? 1 : nn;         // NPE: the ternary unboxes nn to int

Object o = true ? 1 : 2.0;          // 1.0 ← the ternary promotes both branches to double
```

> 💡 **Takeaway:** compare wrappers with `equals`, not `==`; remember `null` unboxing; a ternary with mixed boxed/primitive operands applies numeric promotion.

---

## 6. Operators

```java
int k = 1;  k = k++;                // 1   ← k++ returns the OLD value, then the assignment overwrites it
int m = 1;  m = m++ + ++m;          // 4   (1 + 3): left to right; m++ yields 1 (m becomes 2), then ++m yields 3

1 + 2 + "3" + 4 + 5                 // "3345"   (left to right: 3, then string concatenation)
```

**Short-circuit vs non-short-circuit:**

```java
int cnt = 0;
boolean r1 = (false && (cnt++ > 0));   // right side NOT evaluated
boolean r2 = (false &  (cnt++ > 0));   // right side IS evaluated
// cnt == 1
```

**Shifts:**

```java
-8 >> 1       // -4          arithmetic shift, keeps the sign
-8 >>> 28     // 15          logical shift, fills with 0
1 << 33       // 2           the shift distance is taken mod 32 for int!
1L << 33      // 8589934592
```

**`==` vs `equals` on `String`:** `new String("hi") == "hi"` is `false`; `equals` is `true`; `intern()` returns the pooled instance. (Details in [String](../../03-string/README.md).)

> 💡 **Takeaway:** know evaluation order, which operators short-circuit (`&&`, `||` only), and that shift distances wrap.

---

## 7. Control flow and `switch`

**Classic `switch` falls through** without `break`:

```java
int day = 2; String res;
switch (day) { case 1: res = "one"; case 2: res = "two"; case 3: res = "three"; break; default: res = "x"; }
// res == "three"     ← case 2 ran, fell into case 3, then break
```

**Switch expressions** (Java 14+) use `->`, have no fall-through, return a value, and must be exhaustive:

```java
String sw = switch (day) {
    case 1, 7    -> "weekend";
    case 2, 3, 4 -> { String z = "mid"; yield z + "week"; }   // block body uses yield
    default      -> "other";
};                                                           // "midweek"
```

**Pattern matching for `switch`** (final in Java 21):

```java
Object obj = 42;
String d = switch (obj) {
    case Integer i when i > 40 -> "big int " + i;   // guarded pattern
    case Integer i             -> "int " + i;
    case String s              -> "str";
    default                    -> "other";
};                                                   // "big int 42"
```

**Labeled `break`/`continue`** exit or continue an *outer* loop:

```java
outer:
for (int a = 0; a < 3; a++) {
    for (int b = 0; b < 3; b++) {
        if (b == 2) continue outer;
        if (a == 2) break outer;
        System.out.print(a + "" + b + " ");
    }
}                                   // 00 01 10 11
```

> 💡 **Takeaway:** prefer `->` switch expressions (no fall-through, exhaustive); know the classic fall-through trap for interviews.

---

## 8. Overload resolution

The compiler picks a method in **three phases**; the first phase that finds a match wins:

1. **Widening** (no boxing, no varargs)
2. **Boxing / unboxing** (with widening)
3. **Varargs**

```java
static String f(long x)    { return "long"; }
static String f(Integer x) { return "Integer"; }
static String f(int... x)  { return "varargs"; }

f(1)           // "long"      ← phase 1: int widens to long, beating boxing to Integer
f((short) 1)   // "long"
f(1, 2)        // "varargs"
f()            // "varargs"

static String g(Object o) { return "Object"; }
static String g(String s) { return "String"; }
g(null)            // "String"   ← the most specific type wins
g((Object) "s")    // "Object"   ← overloads are chosen by the STATIC type, not the runtime type

static String h(double d) { return "double"; }
static String h(Object o) { return "Object"; }
h(1)                       // "double"   (widening)
h(Integer.valueOf(1))      // "Object"   (an Integer is an Object, so no unboxing is needed)
```

> 💡 **Takeaway:** widening beats boxing beats varargs; overloads are resolved at **compile time** from static types. (Overriding is the runtime one.)

---

## 9. The arrays toolkit

```java
int[] ar = {3, 1, 2};
int[] cl = ar.clone();  cl[0] = 9;
Arrays.toString(ar) + " " + Arrays.toString(cl)     // [3, 1, 2] [9, 1, 2]   (clone copies the elements)

int[][] g = {{1}, {2}};
int[][] gc = g.clone();  gc[0][0] = 9;
Arrays.deepToString(g)                              // [[9], [2]]   ← clone is SHALLOW: rows are shared

ar.equals(new int[]{3,1,2})                         // false   (arrays use identity equals)
Arrays.equals(ar, new int[]{3,1,2})                 // true
Arrays.deepEquals(new int[][]{{1}}, new int[][]{{1}})   // true

Arrays.toString(Arrays.copyOf(ar, 5))               // [3, 1, 2, 0, 0]   (pads with defaults)
Arrays.toString(Arrays.copyOfRange(ar, 1, 3))       // [1, 2]            (end index is exclusive)
```

**`Arrays.asList` traps:**

```java
Arrays.asList(new int[]{1, 2}).size()       // 1  ← List<int[]> with ONE element (primitives aren't boxed)
Arrays.asList(new Integer[]{1, 2}).size()   // 2

List<Integer> fixed = Arrays.asList(1, 2, 3);
fixed.set(0, 9);                            // ✅ [9, 2, 3]   set is allowed
fixed.add(4);                               // ❌ UnsupportedOperationException (fixed size)

Integer[] boxed = {1, 2, 3};
List<Integer> view = Arrays.asList(boxed);
boxed[0] = 100;                             // view is now [100, 2, 3] ← it's a VIEW over the array
```

Also know: `System.arraycopy` is the fast native copy (handles overlapping ranges); `Arrays.sort` on primitives uses dual-pivot quicksort, on objects a stable merge sort (TimSort); and reference arrays are covariant (see chapter 02).

> 💡 **Takeaway:** `clone()` is shallow, arrays don't override `equals`, and `Arrays.asList` is a fixed-size **view**, not an `ArrayList`.

---

## 10. Characters and Unicode

`char` is a 16-bit UTF-16 code unit. Characters outside the Basic Multilingual Plane (such as emoji) take **two** `char`s (a surrogate pair):

```java
String emoji = "😀";
emoji.length()                              // 2   ← UTF-16 code units
emoji.codePointCount(0, emoji.length())     // 1   ← actual characters (code points)
(int) emoji.charAt(0)                       // 55357   ← a surrogate, not the character
```

> 💡 **Takeaway:** `length()` and `charAt` count code units; use `codePoints()` when characters beyond the BMP matter.

---

## 11. Modern basics

```java
var list = new ArrayList<String>();     // Java 10: local type inference (still statically typed)

String tb = """
    Hello
      World""";                         // Java 15: text block; common indentation is stripped
```

- **`var`** works only for locals with an initializer; it is not a keyword (you can still name a variable `var`).
- **Records** (Java 16) are concise immutable data carriers; see the OOP section when it covers them.
- **`main` is being relaxed:** instance `main`, no `String[]` parameter and unnamed classes arrived as *preview* features in JDK 21 and were finalized in a later release. **Verify on your JDK** before relying on it; the classic `public static void main(String[] args)` works everywhere.
- Java 9 reserved `_`; Java 17 made `strictfp` redundant.

---

## 12. Self-test

Cover the answers and predict the output of each.

<details>
<summary>1. <code>int i = 5; i = i++ * 2 + i;</code> — value of <code>i</code>?</summary>

`i++` yields 5 (i becomes 6), so `5 * 2 + 6 = 16`.
</details>

<details>
<summary>2. <code>Integer a = 1000, b = 1000; a == b</code> and <code>a.equals(b)</code>?</summary>

`false` and `true` — 1000 is outside the cache (−128..127).
</details>

<details>
<summary>3. <code>short s = 1; s = s + 1;</code> — does it compile? What about <code>s += 1;</code>?</summary>

The first fails (`s + 1` is `int`); the second compiles (hidden cast).
</details>

<details>
<summary>4. <code>System.out.println(0.1 + 0.2 == 0.3);</code></summary>

`false` — binary floating point cannot represent 0.1 or 0.2 exactly.
</details>

<details>
<summary>5. <code>void m(Object o)</code> and <code>void m(String s)</code>; what does <code>m(null)</code> call?</summary>

`m(String)` — the most specific applicable overload.
</details>

<details>
<summary>6. <code>List&lt;Integer&gt; l = Arrays.asList(1, 2, 3); l.add(4);</code></summary>

`UnsupportedOperationException` — `asList` returns a fixed-size view.
</details>

<details>
<summary>7. <code>Object o = true ? 1 : 2.0; System.out.println(o);</code></summary>

`1.0` — binary numeric promotion makes both branches `double`.
</details>

<details>
<summary>8. <code>int x = Integer.MAX_VALUE; x++; System.out.println(x);</code></summary>

`-2147483648` — silent overflow; use `Math.incrementExact` if that would be a bug.
</details>

---

## 🎯 Key Takeaways

- Java is **pass-by-value**: object arguments pass a copy of the **reference**.
- Arithmetic promotes to `int` first; **compound assignment hides a cast**; overflow is **silent**.
- Floating point is binary: **no `==`**, no `double` for money, `BigDecimal` from a `String`.
- **Wrapper `==` compares references** (cache −128..127); unboxing `null` throws NPE.
- Overloads are chosen at **compile time**: widening → boxing → varargs.
- `clone()` is shallow; `Arrays.asList` is a fixed-size view; arrays use identity `equals`.
