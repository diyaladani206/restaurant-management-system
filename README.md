# 🍽️ Hestia Hotel – Restaurant Management System

A web-based Restaurant Management System developed using HTML, CSS and JavaScript, with a focus on implementing Data Structures such as **Linked List and Queue**.

The application provides an interactive restaurant interface where users can browse the menu, add items to a cart, place orders and track their order status.

## 📌 Project Overview

Hestia Hotel is a luxury-themed restaurant management web application.

The project demonstrates how real-world restaurant operations can be implemented using fundamental Data Structures.

The main Data Structures used are:

- **Linked List** – Used to manage the shopping cart.
- **Queue (FIFO)** – Used to manage customer orders.

## ✨ Features

- 🏠 Luxury restaurant homepage
- 🍴 Menu with multiple food categories
- 🥗 Starters
- 🍛 Main Course
- 🍰 Desserts
- 🥤 Drinks
- 🛒 Dynamic shopping cart
- ➕ Increase/decrease item quantity
- 💰 Automatic cart total calculation
- 📋 Order Queue
- ⏳ FIFO order processing
- 📊 Order Status Dashboard
- 🔄 Pending → Cooking → Served workflow
- 📱 Responsive design
- ℹ️ About Us section
- 👨‍🍳 Restaurant team section

## 🧠 Data Structures Used

### 1. Linked List

A custom Linked List is used for managing the shopping cart.

Each cart item is stored as a node containing:

- Item ID
- Item name
- Price
- Quantity
- Reference to the next node

Operations implemented:

- Append item
- Find item
- Remove item
- Convert list to array
- Clear cart

This allows items to be dynamically added and removed from the cart.

### 2. Queue

A Queue is used to manage restaurant orders.

Orders follow the **FIFO (First In, First Out)** principle.

Operations implemented:

- Enqueue – Add a new order
- Dequeue – Process the oldest order
- Peek – View the first order
- isEmpty – Check whether the queue is empty
- size – Get the number of orders

## 🔄 Order Processing

The order workflow is:

```text
Customer places order
        ↓
    Order Queue
        ↓
     Pending
        ↓
     Cooking
        ↓
      Served
