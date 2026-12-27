# 📘 Functional Interfaces Handbook

Functional Interfaces are the foundation of **Functional Programming in Java**.

A **Lambda Expression** by itself cannot exist—it always targets a **Functional Interface**. Modern Java features such as **Lambda Expressions**, **Method References**, **Streams**, **Optional**, and **CompletableFuture** all rely on Functional Interfaces.

This handbook helps you understand:

* What Functional Interfaces are
* Why they were introduced
* How Java APIs use Functional Interfaces
* Java's built-in Functional Interfaces
* When to use each Functional Interface
* Interview-oriented coding patterns and questions

---

# 📚 Learning Path

## 🟢 Foundation

Start here to build a strong understanding of Functional Interfaces and the Java 8 programming model.

1. 📖 [Functional Interfaces](./03.1_Functional_Interfaces.md)
2. 📖 [Passing Behavior as a Parameter](./03.2_Passing-Behavior-as-a-Parameter.md)
3. ⭐ 📖 [Common Java APIs Using Functional Interfaces](./03.16_Common_Java_APIs_Using_Functional_Interfaces.md)

---

## 🟡 Core Functional Interfaces

Master the four Functional Interfaces used throughout modern Java.

4. 📖 [Predicate](./03.3_Predicate.md)
5. 📖 [Function](./03.4_Function.md)
6. 📖 [Consumer](./03.5_Consumer.md)
7. 📖 [Supplier](./03.6_Supplier.md)

---

## 🔵 Specialized Functional Interfaces

These are specialized versions of the core Functional Interfaces for common use cases.

8. 📖 [UnaryOperator](./03.7_UnaryOperator.md)
9. 📖 [BinaryOperator](./03.8_BinaryOperator.md)
10. 📖 [BiPredicate](./03.9_BiPredicate.md)
11. 📖 [BiFunction](./03.10_BiFunction.md)
12. 📖 [BiConsumer](./03.11_BiConsumer.md)

---

## 🎯 Interview Preparation

After completing the handbook, strengthen your understanding through revision and practice.

13. 📖 [Choosing the Right Functional Interface](./03.12_Choosing_the_Right_Functional_Interface.md)
14. 📖 [Functional Interfaces Coding Problems](./03.13_Functional_Interfaces_Coding_Problems.md)
15. 📖 [Functional Interfaces Interview Questions](./03.14_Functional_Interfaces_Interview_Questions.md)
16. 📖 [Functional Interfaces Self Assessment](./03.15_Functional_Interfaces_Self_Assessment.md)

---

# 💡 Functional Interface Decision Guide

| Need to...                             | Use                |
| -------------------------------------- | ------------------ |
| Check a condition                      | **Predicate**      |
| Transform one value into another       | **Function**       |
| Perform an action                      | **Consumer**       |
| Generate a value                       | **Supplier**       |
| Transform one value into the same type | **UnaryOperator**  |
| Combine two values of the same type    | **BinaryOperator** |
| Check a condition using two inputs     | **BiPredicate**    |
| Transform two inputs into one result   | **BiFunction**     |
| Perform an action using two inputs     | **BiConsumer**     |

---

## Navigation

⬅️ **[Previous: Lambda (λ) Expression](02_Lambda_Expression.md)**

🏠 **[Home: Java 8 Interview Handbook](../README.md)**

➡️ **[Next: Functional Interfaces](./03.1_Functional_Interfaces.md)**
