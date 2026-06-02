# Rust Banking System

Simple banking system written in Rust.

This project demonstrates:

- Structs and implementations (`struct`, `impl`)
- Ownership and borrowing
- Mutable and immutable references
- Methods with `&self` and `&mut self`
- Collections (`Vec<T>`)
- Iterators (`map`, `sum`, `collect`)
- Basic domain modeling

## Features

### Account
- Create a bank account
- Deposit funds
- Withdraw funds
- Display account summary

### Bank
- Store multiple accounts
- Add accounts to the bank
- Calculate total balance across all accounts
- Generate account summaries

## Project Structure

```rust
Account
├── id
├── holder
└── balance

Bank
└── accounts: Vec<Account>
```

## Example

```rust
let mut bank = Bank::new();

let mut account = Account::new(
    1,
    String::from("Filip")
);

account.deposit(500);
account.withdraw(125);

bank.add_account(account);

println!("{:#?}", bank.summary());
println!("{}", bank.total_balance());
```

Output:

```text
[
    "Filip has a balance of 375",
]

375
```

## Running

Clone the repository:

```bash
git clone https://github.com/your-username/rust-banking-system.git
cd rust-banking-system
```

Run:

```bash
cargo run
```

Build:

```bash
cargo build
```

## Learning Goals

The goal of this project is to practice Rust fundamentals and object-oriented style domain modeling using structs and implementations.