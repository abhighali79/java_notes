# Post Increment and Pre Increment in Java

---

## 1. Post Increment — `i++` (Use it, then increment)

**Rule:** Use the current value first, then increment.

### Examples

**Example 1:**
```
I = 1;
I = I++ + I++ + I++ + I++
  =  1  +  2  +  3  +  4  = 10
```

**Example 2:**
```
I = 1;
I = I++ + I + I++ + I++ + I + I++ + I++ + I++
  =  1  + 2 + 2+3 + 4  + 4 +  5  +  6  +  7  = 27
```

**Example 3:**
```
I = 1;
I = I++ + I++ + I + I + I + I++ + I++
  =  1  +  2  + 3 + 3 + 3 +  5  +  6  = 24
```

---

## 2. Pre Increment — `++i` (Increment first, then use it)

**Rule:** Increment the value first, then use the incremented value.

### Examples

**Example 1:**
```
I = 1;
I = ++I + I + ++I + ++I + I
  =  2  + 2 +  3  +  4  + 4  = 15
```

**Example 2:**
```
I = 1;
I = ++I + ++I + ++I + ++I + I + ++I + I + ++I
  =  2  +  3  +  4  +  5  + 5 +  6  + 6 +  7  = 38
```

---

## Summary Table

| Type | Symbol | Rule | Description |
|------|--------|------|-------------|
| Post Increment | `i++` | Use, then increment | Current value used in expression, then `i` is incremented |
| Post Decrement | `i--` | Use, then decrement | Current value used in expression, then `i` is decremented |
| Pre Increment | `++i` | Increment, then use | `i` is incremented first, then new value is used |
| Pre Decrement | `--i` | Decrement, then use | `i` is decremented first, then new value is used |

---

## Summary

Post-increment (`i++`) uses the current value first and then increments. Pre-increment (`++i`) increments first and then uses the new value. These operators are commonly used in loops and complex expressions.
