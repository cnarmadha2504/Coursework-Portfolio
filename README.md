# ☕ The Coffee Nook System

Assignment 01 (Python Fundamentals): a Jupyter notebook that helps a small coffee shop handle register calculations, loyalty rewards, inventory, customer records and sales logging.

## Contents

| Part | Topic | What it does | Python concepts |
|---|---|---|---|
| 1 | Store setup and orders | Stores the shop name, coffee price ($3.50) and sales tax rate (8%), then calculates subtotal, tax and total | Variables, `input()`, type casting |
| 2 | Discounts and loyalty | Applies a volume discount, prints a receipt and checks for a free cookie | `if / elif / else`, logical operators, f-strings |
| 3 | Daily operations | Counts down 5 available cups | `while` loop |
| 4 | Reusable helpers | Calculates tips, adds tax and totals loyalty points | Functions, default arguments, `lambda`, recursion |
| 5 | Customer data | Manages location, menu, unique customers and a profile; raises prices by 10% | Tuple, list, set, dictionary, `for` loop |
| 6 | Storage and error handling | Writes and reads the daily sales file; validates a table number | File I/O, `try / except / else / finally` |

## Business rules

**Volume discount** (a flat amount taken off the total after tax):

| Coffees ordered | Discount |
|---|---|
| 10 or more | $5 |
| 5 to 9 | $2 |
| Fewer than 5 | $0 |

**Free cookie:** the customer answers `yes` to the loyalty question and the total before discount is over $10.

**Loyalty points:** 10 points for each consecutive visit day.
