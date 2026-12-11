# bank-management-c-mini-project
a console bank management system with user accounts, deposits, withdrawals, transaction history and an admin menu.
# Bank Management System in C

A console-based bank management program written in C. It was our college mini project after a 3-day C training, so it sticks to the basics: arrays, strings, functions, loops and conditionals. No structs, pointers or file handling.

There are two sides to the program. Customers can create an account and manage their money. An admin can look after the users.

## Features

**Customer menu**
- Create an account (username with no spaces, password of at least 4 characters)
- Log in (3 attempts allowed)
- Deposit and withdraw money
- Check balance
- See your own transaction history

**Admin menu**
- View all users and their balances
- Add money to a user's account
- Delete a user
- Set a minimum withdrawal amount

## How to run

You need a C compiler such as GCC.

```
gcc bank_management.c -o bank
./bank
```

On Windows, run `bank.exe` instead of `./bank`.

## Admin login

| Username | Password |
|----------|----------|
| admin    | admin12  |

## Limits

- Up to 20 accounts
- Up to 100 transactions in total
- Each deposit, withdrawal or admin top-up must be between Rs 1 and Rs 100000
- Data is kept in arrays only, so everything is lost when the program exits

## C concepts used

- 1D and 2D arrays
- Strings (`strcmp`, `strcpy`, `strlen`)
- Functions with and without parameters, and with return values
- `if`, `else if`, `else`, nested `if` and `switch`
- `for`, `while` and `do-while` loops

## Team VisionX

- Sirigiri Krishna
- Upendra Kumar Kulkarni
- Pavan
- Sri Chaitanya
- Shashi Vardhan
- Akshith Reddy
