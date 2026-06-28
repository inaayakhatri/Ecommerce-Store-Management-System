# E-Commerce Store Management System

A fully offline desktop POS and store management app for small Pakistani retailers — built in **C++ with Qt 6**, featuring dual-role access (admin and customer), real-time cart management, and file-persisted data across sessions.

![C++](https://img.shields.io/badge/C++-17-blue?logo=cplusplus&logoColor=white)
![Qt](https://img.shields.io/badge/Qt-6-green?logo=qt&logoColor=white)
![CMake](https://img.shields.io/badge/Build-CMake-red)
![Platform](https://img.shields.io/badge/Platform-Linux-orange?logo=linux&logoColor=white)
![OOP](https://img.shields.io/badge/OOP-Inheritance%20%7C%20Encapsulation%20%7C%20Abstraction-purple)

---

## Motivation

Small stores across Pakistan manage inventory with paper notebooks or Excel sheets. Cloud-based platforms like Shopify and WooCommerce are built for online businesses — they need internet, cost money, and are too complex for a local shopkeeper.

This app is a focused, offline alternative. It handles everything a small store actually needs: product management, customer ordering, cart handling, and a full order history — wrapped in a clean GUI so it's accessible without technical knowledge.

---

## Features

### Customer
- Register and log in securely
- Browse the product catalog with **search and category filter**
- Add/remove items from a persistent cart with a live running total
- Checkout with selectable payment method
- View complete personal order history, filterable by status (pending / confirmed / cancelled)

### Admin
- Register via a protected staff code
- Full **CRUD on products** — add, edit, delete
- View all customer orders across the system
- Update order statuses in real time
- Monitor the full customer registry

### System
- **Offline-first** — zero internet dependency
- **Persistent storage** via CSV files — all data survives app restarts
- **Dark/light theme toggle**
- Single executable, dual-role access from one login screen

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | C++ 17 |
| GUI Framework | Qt 6 |
| Build System | CMake |
| Data Storage | CSV (flat file) |
| IDE | VS Code |
| OS | Linux (Fedora) |

---

## OOP Design

The project applies four core OOP principles taught in the course:

- **Inheritance** — `CustomerPage` and `AdminPage` share a common base; Qt's `QWidget` hierarchy is extended throughout
- **Encapsulation** — all entity data (cart items, products, orders) is private, accessed via public methods
- **Abstraction** — the GUI layer is fully decoupled from file I/O and business logic
- **Polymorphism** — Qt's signal/slot system enables runtime dispatch between UI components

### Class Snapshot

```cpp
class CustomerPage : public QWidget {
    Q_OBJECT

public:
    explicit CustomerPage(QWidget *parent = nullptr);
    ~CustomerPage();

    void setProfile(const QString &username);
    void loadProducts();
    void loadOrders();
    void updateCartView();
    void loadCart(const QString &username);
    void saveCart(const QString &username);
    void clearCart();
    Cart& getCart();

    void applyProductFilters();
    QString getSelectedProductName() const;
    int getSelectedOrderIndex() const;
    QString getSelectedOrderFilter() const;

    void setOrderItems(const QVector<QPair<QString, int>>& orders);
    void setPopularProducts(const QStringList& products);
    void setTheme(bool isDark);
};
```

---

## Architecture

```
┌─────────────────────────────────────────┐
│               Qt 6 GUI Layer            │
│   LoginWindow → AdminPage / CustomerPage│
└────────────────────┬────────────────────┘
                     │ signals / slots
┌────────────────────▼────────────────────┐
│            Business Logic               │
│   Cart · Order · Product · Auth         │
└────────────────────┬────────────────────┘
                     │ read / write
┌────────────────────▼────────────────────┐
│            CSV File Storage             │
│   products.csv · orders.csv · users.csv │
└─────────────────────────────────────────┘
```

---

## Getting Started

### Prerequisites

- Qt 6.x ([download](https://www.qt.io/download))
- CMake ≥ 3.16
- A C++17-compatible compiler (GCC or Clang)

### Build

```bash
git clone https://github.com/inaayakhatri/ecommerce-store-management.git
cd ecommerce-store-management

mkdir build && cd build
cmake ..
make
./StoreManagement
```

> **Note:** Tested on Fedora Linux. Should build on any Linux distro with Qt 6 installed. Windows/macOS support not verified.

---

## Project Structure

```
├── src/
│   ├── main.cpp
│   ├── loginwindow.cpp / .h
│   ├── adminpage.cpp / .h
│   ├── customerpage.cpp / .h
│   ├── cart.cpp / .h
│   ├── product.cpp / .h
│   └── order.cpp / .h
├── data/
│   ├── products.csv
│   ├── orders.csv
│   └── users.csv
├── CMakeLists.txt
└── README.md
```

---

## Known Limitations

- **Single machine only** — no network or cloud sync
- **Simulated payments** — card input is UI-only; no real validation or charges
- **No product images** — text-based catalog only

---

## Roadmap

- [ ] Product image upload and display
- [ ] Customer review and rating system
- [ ] Discount and coupon engine
- [ ] SQLite backend to replace CSV storage
- [ ] Printable receipts and sales reports (PDF export)
- [ ] Role-based admin permissions (product admin, order admin, etc.)

---

## References

- [Qt 6 Documentation](https://doc.qt.io/qt-6/)
- [C++ Reference](https://en.cppreference.com/)
- [CMake Documentation](https://cmake.org/documentation/)

---

## Author

**Inaaya Khatri** — CS Student @ FAST-NUCES Karachi  
[LinkedIn](https://linkedin.com/in/inaayakhatri) · [GitHub](https://github.com/inaayakhatri)

*Built as the final project for OOP (Spring 2026), Section BCS-2B.*
