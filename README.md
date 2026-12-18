# Mini Store Inventory and Sales System

A menu-driven Python program that manages a small store's products, shopping cart, discounts, checkout, restocking and sales summaries during a working session.

Built as my **Month 1 project** in the AI Engineering 2.0 programme at Ayonaire Academy, using core Python only (no external libraries).

## What it does

| Menu option | Action |
|---|---|
| 1 | View all products |
| 2 | Search products by name, or show a category |
| 3 | Add a product to the cart |
| 4 | Change the quantity of a product in the cart |
| 5 | Remove a product from the cart |
| 6 | View the cart with item subtotals |
| 7 | Checkout |
| 8 | Cancel the purchase |
| 9 | Restock a product |
| 10 | Sales summary |
| 11 | Low stock report |
| 12 | Exit |

## Business rules

- **Products:** the store starts with 9 products across 4 categories. Each has a unique code, name, category, price and stock quantity.
- **Cart:** adding the same product again increases its quantity. Each item shows a subtotal (price x quantity).
- **Stock checks:** quantities below 1, or above the available stock, are rejected. Adding to the cart does not reduce stock. Stock only reduces when checkout succeeds.
- **Discounts:** a subtotal of ₦20,000 or more gets 5% off. A subtotal of ₦50,000 or more gets 10% off.
- **Checkout:** shows the subtotal, discount and final total, then accepts the amount paid. Insufficient payment is rejected, and change is calculated when payment is enough.
- **Sales records:** every successful sale gets a unique ID (S1, S2, ...), a copy of the items and prices at the time of sale, and then stock is reduced and the cart is cleared.
- **Sales summary:** successful transactions, total sales after discounts, total units sold, and the best-selling product(s) by quantity. If products tie, all of them are shown.
- **Low stock:** products with fewer than 5 units remaining are flagged.

## Example

```
--- CHECKOUT ---

Code   Product              Qty    Price   Subtotal
P001   Rice 5kg               4    7,500     30,000

Subtotal: ₦30,000.00
Discount: ₦1,500.00
Final total: ₦28,500.00
Sale S1 successful. Change: ₦11,500.00
```

## How to run

1. Install Python 3 and either Jupyter Notebook or VS Code with the Jupyter extension.
2. Download or clone this repository.
3. Open `mini_store_system.ipynb`.
4. Run all the cells, in order. The last cell starts the program.
5. Type an option number (1 to 12) when prompted, and follow the prompts.

No extra packages are needed.

## How it is built

- Product data is stored in a dictionary of dictionaries, and the cart is a dictionary of product codes and quantities.
- Sales records are stored in a list.
- Each task has its own function (for example `add_to_cart`, `calculate_bill`, `checkout`, `sales_summary`), and the menu functions only collect input and call them.
- Input is validated with loops and `try`/`except`, so invalid numbers do not crash the program.

**Concepts practised:** functions, dictionaries, lists, loops, conditionals, f-string formatting, input validation and menu-driven program design.

## Author

**Joy Kasarachi**
Operations Systems Specialist · AI/ML Engineering

I build workflow automation and operations systems for service businesses. This project applies the same thinking, with clear rules, tracked records and no manual calculations, to a small inventory and sales system in Python.