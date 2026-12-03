# Bookstore Management System

A JavaFX desktop app for a small bookstore, built as the final project for COE 528 (Object-Oriented Engineering Analysis and Design) at Toronto Metropolitan University. An owner manages books and customer accounts; customers buy books, earn loyalty points, and spend them on discounts.

<p align="center">
  <img src="docs/screenshots/06-customer-store.png" width="600" alt="Customer store screen with points and status">
</p>

## Features

- **Login for two roles.** The owner (`admin`) and customers sign in on the same screen and land on different menus.
- **Owner tools.** Add books with a price, and register new customer accounts.
- **Shopping.** Customers see every book with its price and can buy it normally or with points.
- **Loyalty points.** Every $1 spent earns 10 points. With **Buy with Points**, every 100 points takes $1 off, and the rest of the price is paid normally (and still earns points).
- **Status tiers.** Customers are **Silver** below 1,000 points and **Gold** from 1,000 points up.

## Design: the State pattern

Each screen is a state object, and one context object switches between them:

| Class | Role |
| --- | --- |
| `ScreenState` | Interface every screen implements (`display()`) |
| `ScreenContext` | Holds the window and the store data; `setState()` swaps the current screen |
| `LoginState` | Checks credentials and routes to the owner or customer menu |
| `OwnerStartState`, `OwnerBooksState`, `OwnerCustomersState` | Owner menu, add book, add customer |
| `CustomerStartState`, `CustomerCostState` | Store with buy buttons, purchase receipt |
| `BookStore`, `Book`, `Customer` | Model: inventory, accounts, points and status |

Adding a screen means adding one class that implements `ScreenState`; the other screens don't change.

## Screenshots

| Login | Owner menu | Add a book |
| --- | --- | --- |
| <img src="docs/screenshots/01-login.png" width="260" alt="Login screen"> | <img src="docs/screenshots/02-owner-menu.png" width="260" alt="Owner menu"> | <img src="docs/screenshots/03-owner-add-book.png" width="260" alt="Owner add book screen"> |

| Purchase receipt | Buy with points |
| --- | --- |
| <img src="docs/screenshots/05-purchase-receipt.png" width="380" alt="Receipt after a normal purchase"> | <img src="docs/screenshots/07-buy-with-points.png" width="380" alt="Receipt after buying with points"> |

## Run it

Requires JDK 21 or newer. The Maven wrapper downloads Maven and JavaFX for you.

```sh
# macOS / Linux
./mvnw clean javafx:run

# Windows
mvnw.cmd clean javafx:run
```

Or open the project in IntelliJ IDEA and run `project528.bookstore.BookStoreApp` through the Maven `javafx:run` goal.

**Demo accounts**

| Role | Username | Password |
| --- | --- | --- |
| Owner | `admin` | `admin` |
| Customer | `john` | `john` |

The store starts with three demo books: Java Programming ($50), Design Patterns ($70) and Algorithms ($80).

## Limitations

- Data lives in memory only, so books, customers and points reset when the app closes.
- Passwords are stored in plain text and the owner login is fixed. This is a course project, not a production system.

---

Built by [Miikka11212](https://github.com/Miikka11212) for COE 528.
