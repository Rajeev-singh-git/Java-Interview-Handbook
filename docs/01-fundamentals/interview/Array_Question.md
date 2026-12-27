# 📚 Java Array – Internal Memory Behavior (Interview Q&A)

## Table of Contents

1. [What happens internally when you initialize a[0] = new int[3];? Is there a default value for its elements? If yes, what is it?](#-q-1--what-happens-internally-when-you-initialize-a0--new-int3-is-there-a-default-value-for-its-elements-if-yes-what-is-it)
2. [When we declare a 2D array like int[][] a = new int[2][];, what is the default value of a[0], and why?](#-q-2--when-we-declare-a-2d-array-like-int-a--new-int2-what-is-the-default-value-of-a0-and-why)
3. [Why does System.out.println(a[0][0]) throw a NullPointerException before initializing a[0]?](#-q3-why-does-systemoutprintlna00-throw-a-nullpointerexception-before-initializing-a0)
4. [If a[0] is of type int[], and int has a default of 0, then why isn’t a[0] also 0 by default?](#-q4-if-a0-is-of-type-int-and-int-has-a-default-of-0-then-why-isnt-a0-also-0-by-default)
5. [Can we initialize different rows of a 2D array with different sizes in Java?](#-q5-can-we-initialize-different-rows-of-a-2d-array-with-different-sizes-in-java)
6. [What's the difference between int[][] a = new int[2][3]; and int[][] a = new int[2][];?](#-q6-whats-the-difference-between-int-a--new-int23-and-int-a--new-int2)
7. [What does System.out.println(a) print after int[][] a = new int[2][];?](#-q7-what-does-systemoutprintlna-print-after-int-a--new-int2)
8. [Why does printing an array show [I@3e25a5 instead of something readable?](#-q8-why-does-printing-an-array-show-i3e25a5-instead-of-something-readable)

      - [Set 2](#set-2)

1.[How many objects are created in total during the execution of below code snippet?](#1-how-many-objects-are-created-in-total-during-the-execution-of-this-code-snippet)   

---

## 📚 Java  Array – Internal Memory Behavior (Interview Q&A)

### **💬 Q 1 : What happens internally when you initialize `a[0] = new int[3];`? Is there a default value for its elements? If yes, what is it?"**

---

When you execute `a[0] = new int[3];`, Java allocates memory on the heap for a new one-dimensional `int` array of size 3.

**Internally:**

- A contiguous block of memory is created for 3 integers.
- The reference `a[0]` now holds the memory address of that array (i.e., it’s no longer `null`).

**Default Values:**

Yes, Java automatically assigns **default values** to all elements in the new array.

Since it's an `int[]`, the default value for each element is:

```
0
```

So after initialization:

```java
System.out.println(Arrays.toString(a[0]));  // Output: [0, 0, 0]
```

---

If you now try:

```java
System.out.println(a[0][0]); // Output: 0
```

It works perfectly, because:

- `a[0]` is no longer `null`
- `a[0][0]` is an actual `int` initialized to `0` by default

---

### **💬 Q 2 : W**hen we declare a 2D array like `int[][] a = new int[2][];`, what is the default value of `a[0]`, and why?

- When you declare:

    ```java
    int[][] a = new int[2][];
    ```

  Java creates a 1D array of 2 **references** to `int[]`, but doesn't yet allocate memory for the inner arrays.

  Without initializing the inner array, its elements don’t exist in memory — only the reference is created and set to `null`

- So initially:

    ```java
    a[0] = null
    a[1] = null
    ```

- Each reference slot is set to `null` by default — it **doesn't point to any memory location** in the heap yet.
- When you later do:

    ```java
    a[0] = new int[3];
    ```

    - Now memory is allocated in the heap for `int[3]`
    - And `a[0]` now contains the **heap address** of that array instead of `null`

👉 **Default values apply only when memory is actually allocated.**

So yes — even if the inner arrays are of type `int[]` (which defaults to `0`),

**no memory is allocated for their elements until the inner arrays themselves are initialized.**

➡️ **Until then, only the reference is created — and it is set to `null`.**

---

### 💬 **Q3: Why does `System.out.println(a[0][0])` throw a `NullPointerException` before initializing `a[0]`?**

✅ **Answer:**

Because `a[0]` is `null`, there is **no array object** to access `a[0][0]`.

Trying to access an index inside a `null` reference causes a `NullPointerException`.

---

### 💬 **Q4: If `a[0]` is of type `int[]`, and `int` has a default of 0, then why isn’t `a[0]` also 0 by default?**

✅ **Answer:**

Because `a[0]` is not an `int`, it’s a **reference to an `int[]`**, and **references default to `null`**, not to the type’s default value.

---

### 💬 **Q5: Can we initialize different rows of a 2D array with different sizes in Java?**

✅ **Answer:**

Yes — Java allows **jagged arrays**, since it uses an **array-of-arrays** implementation.

```java
int[][] a = new int[2][];
a[0] = new int[3];
a[1] = new int[1];
```

Each row can be a different size, improving memory efficiency.

---

### 💬 **Q6: What's the difference between `int[][] a = new int[2][3];` and `int[][] a = new int[2][];`?**

| Declaration | Behavior |
| --- | --- |
| `new int[2][3]` | Both outer and inner arrays are created and fully initialized. |
| `new int[2][]` | Only the outer array is created; inner arrays are `null`. |

---

### 💬 **Q7: What does `System.out.println(a)` print after `int[][] a = new int[2][];`?**

✅ **Answer:**

It prints something like:

```java
[[I@3e25a5
```

Explanation:

- `[[I` = 2D array of `int`
- `@3e25a5` = hashcode in hex
- This is Java’s default `toString()` behavior for arrays.

---

### 💬 **Q8: Why does printing an array show `[I@3e25a5` instead of something readable?**

✅ **Answer:**

It **is** the `ClassName@hashcode` format. Arrays do not override `toString()`, so they use `Object.toString()`, which returns `getClass().getName() + "@" + Integer.toHexString(hashCode())`.

The only unusual part is the **class name** the JVM gives to array classes:

- `[I` = `int[]`
- `[[I` = `int[][]`
- `[Ljava.lang.String;` = `String[]`

To print the contents, use `Arrays.toString(a)` (1D) or `Arrays.deepToString(a)` (nested).

---

---

---

## Set 2

---

### 1.) How many objects are created in total during the execution of this code snippet?

### How many objects become eligible for garbage collection by the end of this code snippet's execution?

```java
int[][] a = new int[3][2];
a[0] = new int[3];
a[1] = new int[4];
a = new int[4][3];
```

✅ **Answer:**

🔍 Step-by-Step Analysis:

Step 1: `int[][] a = new int[3][2];`

- Creates:
    - **1 outer array** (size 3)
    - **3 inner arrays**, each of size 2 (Java automatically initializes each row)

✅ Total so far: **4 objects**

- `a`: → [int[2], int[2], int[2]]

---

Step 2: `a[0] = new int[3];`

- Creates a new `int[3]` object
- Replaces the original `a[0]` (which was `int[2]`)

♻️ Original `a[0]` becomes **unreferenced**

✅ Created: +1

♻️ GC: +1

---

Step 3: `a[1] = new int[4];`

- Creates a new `int[4]` object
- Replaces the original `a[1]` (which was `int[2]`)

♻️ Original `a[1]` becomes **unreferenced**

✅ Created: +1

♻️ GC: +1

---

Step 4: `a = new int[4][3];`

- Creates:
    - **1 new outer array** (size 4)
    - **4 new inner arrays** (each `int[3]`)
- The previous outer array (of size 3) and **all** its inner arrays (current and replaced) are now unreferenced.

Here's the breakdown:

- The **outer array** from step 1 is now unreferenced → GC ✅
- `a[0] = new int[3]` → now unreachable → GC ✅
- `a[1] = new int[4]` → now unreachable → GC ✅
- `a[2]` (original `int[2]` from step 1) → still there → GC ✅

✅ Created: +5

♻️ GC: +4 (outer array + 3 inner arrays: [2 replaced + 1 untouched])

---

🔄 Final Totals:

| Description | Count |
| --- | --- |
| **Total objects created** | 4 (step 1) + 1 + 1 + 5 (step 4) = **11** |
| **Eligible for GC** | 1 (`a[0]` old) + 1 (`a[1]` old) + 1 (`a[2]`) + 1 (outer) + 2 (replaced arrays) = **6** |

---

✅ Correct Final Answer:

- **Total objects created:** `11`
- **Objects eligible for GC:** `6`

### Q.) What will be output?

```java
class Test {
    public static void main(String[] args) {
        String[] argh = {"A", "B"};
        args = argh;
        System.out.println(args.length); // 2

        for (int i = 0; i <= args.length; i++) {
            System.out.println(args[i]);
        }
    }
}
```

✅ **Answer:**

```java
2
A
B
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: 2

```

### Q.) What will be output?

```java
class Test {
    public static void main(String[] args) {
        String[] argh = {"A", "B"};
        args = argh;
        System.out.println(args.length);//2
        for (int i = 0; i < args.length; i++) {
            System.out.println(args[i]);
        }
    }
}
```

✅ **Answer:**
```java
2
A
B
```
