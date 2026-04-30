# Hotel Room Booking System 🏨

A simple console-based Hotel Room Booking System built in C++.
This project was made as a Data Structures & Algorithms assignment.

---

## DSA Concepts Used

| Concept | How It Is Used |
|---|---|
| Vector (array) | Stores all room data — the main data structure |
| Struct | Defines what a Room looks like (number, type, price, etc.) |
| Linear Search | Scans rooms one by one to find a room by number — O(n) |
| Bubble Sort | Sorts rooms by price from cheapest to most expensive — O(n²) |

---

## Features

- View all rooms with type, price, and booking status
- Book a room by entering room number and guest name
- Cancel a booking
- Search for a room by number
- Sort rooms by price

---

## How to Run

**Compile:**
```
g++ hotel_booking.cpp -o hotel
```

**Run:**
```
./hotel
```

---

## File Structure

```
├── hotel_booking.cpp   # Main source code
└── README.md           # This file
```

---

## Requirements

- g++ compiler
- C++11 or later
- No external libraries needed
