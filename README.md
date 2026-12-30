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

## Requirements

- Python 3.6 or later
- Jupyter Notebook, JupyterLab, VS Code or Google Colab
- No third-party Python libraries

## How to run

1. Open `_The_Coffee_Nook__System.ipynb`.
2. Run the cells in order from top to bottom, as later cells use earlier variables.
3. Answer the prompts:
   - Number of coffees (a whole number)
   - Loyalty membership (`yes` or `no`, in lowercase)
   - Table number

## Example

For an order of 9 coffees:

| Item | Amount |
|---|---|
| Subtotal | $31.50 |
| Tax (8%) | $2.52 |
| Total | $34.02 |
| Discount | $2.00 |
| **Amount to pay** | **$32.02** |

## Output file

Part 6 creates `daily_sales.txt` in the working directory and overwrites it on each run. The sales figure ($150.50) is a fixed sample value.
