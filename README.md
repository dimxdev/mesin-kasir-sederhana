**English** | [Bahasa Indonesia](README.id.md)

# Mesin Kasir Sederhana (Simple Cashier Machine)

A command-line cashier program for a fictional cosmetics store, "Toko Kosmetik SID", written in C. A cashier enters the buyer's name, picks products by code, enters quantities, and the program prints a receipt, applies a discount for large quantities, calculates the change, and shows the remaining stock.

It was written to practice core C concepts (arrays, loops, conditionals, input and output) on something that resembles a real task: serving customers and keeping stock consistent. The whole program is in one source file, `kasir_sederhana.c`.

## Screenshots

<p align="center">
  <img src="docs/screenshots/mesin-kasir-1.webp" width="100%" alt="Mesin Kasir Sederhana" />
</p>
<p align="center">
  <img src="docs/screenshots/mesin-kasir-2.webp" width="49%" alt="Mesin Kasir Sederhana" />
  <img src="docs/screenshots/mesin-kasir-3.webp" width="49%" alt="Mesin Kasir Sederhana" />
</p>

## Features

- Shows the current date and time at the top of each transaction.
- Buyer name input.
- A catalog of 30 cosmetic products (lipstick, foundation, sunscreen, serum, perfume, and so on), each with a fixed price in rupiah and a starting stock.
- Product selection by two-digit code, with a quantity prompt. Purchases that exceed the available stock are rejected.
- Stock is reduced automatically after each purchase.
- Removal of an item that was just added, which returns its quantity to stock and subtracts it from the total.
- A 10% discount when the quantity of one item is greater than 5.
- A receipt per item (price, quantity, total, discount, amount to pay) and a running grand total.
- Payment input, change calculation, and a list of the remaining stock.
- After one buyer is done, a new transaction can start. When the program ends, it prints the total of all purchases for the day.

## Tech stack

- C (standard library only: `stdio.h`, `time.h`)

## How it works

1. Prices and starting stock are kept in two arrays of 30 integers, indexed by product code minus one.
2. A loop prints the product list with current stock, reads a product code and a quantity, then prints the receipt line for that item.
3. The inner loop repeats while the cashier answers `Y` to "add another purchase". The outer loop repeats while the cashier answers `Y` to "start a new purchase process".
4. Stock lives in a global array, so it carries over from one buyer to the next within a single run. Nothing is saved to disk.

## Project structure

```
kasir_sederhana.c        main source file (the whole program)
docs/screenshots/        screenshots used in this README
```

## Getting started

### Prerequisites

A C compiler such as GCC (MinGW on Windows, or GCC on Linux and macOS).

### Compile and run

```bash
gcc -o kasir kasir_sederhana.c
./kasir
```

On Windows, the output file can be named `kasir.exe` and started with `kasir.exe`.

The source calls `atoi` without including `<stdlib.h>`. Older compilers accept this with a warning. If your compiler reports it as an error, add `#include <stdlib.h>` at the top of the file.

## Context

Final assignment for the Algorithms and Programming course, first semester, 2023.
