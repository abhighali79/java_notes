# Switch Case in Java

---

## Definition

**Switch case** is used for **pattern matching**. The particular case will be executed based on the input.

---

## Syntax

```java
switch ( character )
{
    case charseq : statement ;
                   break;
    case charseq : statement ;
                   break;
    default : statement ;
              break;
}
```

---

## Example

```java
class Demo {
    public static void main(String[] args) {
        int input = 3;
        switch ( input )
        {
            case 1 : System.out.println("FCD");
                     break;
            case 2 : System.out.println("FC");
                     break;
            default : System.out.println("Invalid input");
                      break;
        }
    }
}
```

**Output:** `Invalid input` (because `input = 3` does not match case 1 or case 2)

---

## Important Notes

- `break` is used to exit the switch block after a matching case executes.
- If `break` is omitted, execution **falls through** to the next case.
- `default` is executed when no case matches the input.
- Switch works with `int`, `char`, `String`, and `enum` types.

---

## Summary

Switch case is used for pattern matching where a specific case executes based on the value of a variable. Each case ends with `break` to prevent fall-through. The `default` case handles unmatched inputs.
