# 🛒 E-Commerce System — C++ Data Structures

> Console shopping system with custom DSA implementations | C++ · Templates · Linked List · Stack · Queue

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)

---

## 🌟 Overview

A console-based e-commerce system with shopping cart, product catalog, and admin/user interfaces — built **entirely with custom data structures** (no STL containers for core logic). Demonstrates template classes, linked lists, and dynamic memory management.

---

## 🏗️ Custom Data Structures

| Structure | Type | Role in System |
|-----------|------|----------------|
| `MyStack<T>` | Template class | Navigation history / undo operations |
| `MyQueue<T>` | Template class | Order processing queue |
| `MyLinkedList` | Linked list | Shopping cart (CartItem chain) |

---

## ✨ Features

| Role | Capabilities |
|------|-------------|
| 👤 **User** | Browse product catalog, add to cart, view cart, checkout |
| 🔑 **Admin** | Add/remove products, manage inventory, view orders |

**Smart cart:** Adding the same product increments quantity instead of creating duplicates (with proper memory cleanup).

---

## 🏗️ Architecture

```
main()
  ├── Admin Menu
  │     ├── Add Product
  │     ├── Remove Product
  │     └── View Orders (MyQueue)
  │
  └── User Menu
        ├── Browse Products
        ├── Add to Cart (MyLinkedList)
        ├── View Cart
        └── Checkout
```

---

## 🧠 DSA Concepts Demonstrated

- **Templated classes** — `MyStack<T>` and `MyQueue<T>` generic for any type
- **Custom linked list** — manual pointer traversal and node management
- **Duplicate handling** — merge-on-insert for same product in cart
- **Memory management** — `delete` on replaced/duplicate nodes

---

## 🚀 Compile & Run

```bash
g++ final.cpp -o ecommerce
./ecommerce
```

**Startup:**
```
1. Admin
2. User
0. Exit
Enter Choice:
```

---

## 📁 Files

```
ecommerce-dsa-cpp/
└── final.cpp    # Complete source (MyStack + MyQueue + MyLinkedList + Product + main)
```
