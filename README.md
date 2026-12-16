# Console E-Commerce · Python

A small command-line shopping cart application developed independently by Mouad Abousad as a learning project.

## Features

| Menu option | Action |
|---|---|
| 1 | Add an item to the cart |
| 2 | View cart contents |
| 3 | Checkout and view the total |
| 0 | Exit |

## Learning focus

Python fundamentals, menu-driven interaction and basic shopping-cart workflows.

## Project scope

This is an educational console application, not a production e-commerce service. It does not claim real payment processing or a deployed storefront.

## Run locally

From the repository root, use Python 3:

```sh
python ecco.py
```

The script uses only the Python standard library. Keep `products.json` and `cart.json` in the working directory. The first is the practice catalog; the script reads and writes the second. Checkout prints a simulated total and clears the cart. To try a clean run without changing your local cart, use a disposable copy of both JSON files and the script.

## Repository notes

The HTML, CSS and slide JavaScript files belong to a separate presentation and are not required for the shopping cart. Automated tests are not included. Try numeric product IDs and positive quantities; the prototype does not handle every invalid input.
