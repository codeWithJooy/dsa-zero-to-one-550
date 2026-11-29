
# Q001. Classify a Number

**Category:** Conditional Reasoning  
**Difficulty:** Beginner  
**Estimated Time:** 10–15 minutes  
**Prerequisites:** Variables, input/output, if-else statements

---

## 1. Problem Statement

Given an integer `N`, determine whether the number is:

- Positive
- Negative
- Zero

Print the appropriate classification.

## 2. Input Format

A single integer `N`.

## 3. Output Format

Print exactly one of the following:

- `Positive`
- `Negative`
- `Zero`

## 4. Examples

### Example 1

**Input:**
```text
10
```

**Output:**
```text
Positive
```

**Explanation:** 10 is greater than zero.

### Example 2

**Input:**
```text
-5
```

**Output:**
```text
Negative
```

**Explanation:** -5 is less than zero.

### Example 3

**Input:**
```text
0
```

**Output:**
```text
Zero
```

**Explanation:** Zero is neither positive nor negative.

## 5. Constraints

- `-10^9 <= N <= 10^9`

## 6. Learning Objectives

After solving this problem, you should understand:

- How to take integer input.
- How to use comparison operators.
- How to implement if-else-if conditions.
- How to handle boundary cases such as zero.

## 7. Hints

1. First check whether `N` is greater than zero.
2. If not, check whether `N` is less than zero.
3. If neither condition is true, the number must be zero.

## 8. Edge Cases to Consider

- A positive number.
- A negative number.
- Zero.
- The minimum and maximum values allowed by the constraints.

## 9. Challenge

Solve this problem without using nested if-else statements.

## 10. Solution Checklist

- [ ] C++
- [ ] Java
- [ ] Python
- [ ] JavaScript

## 11. Complexity Analysis

After implementing your solution, record:

- **Time Complexity:** 
- **Space Complexity:** 
- **Reasoning:** 
