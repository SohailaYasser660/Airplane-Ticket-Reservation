# ✈️ Airplane Ticket Reservation System

A Java-based desktop application for managing airline reservations, passengers, and flights. Built with a Swing GUI and backed by custom data structures (Linked List and Stack).

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Data Structures Used](#data-structures-used)
- [Class Descriptions](#class-descriptions)
- [Getting Started](#getting-started)
- [How to Use](#how-to-use)
- [Screenshots](#screenshots)
- [Requirements](#requirements)

---

## Overview

The **Airplane Ticket Reservation System** is a Java desktop application that simulates a basic airline booking platform. Users can add passengers and flights, create and manage reservations, update seat assignments, and recover deleted reservations via an undo feature — all through an intuitive graphical interface.

---

## Features

| # | Feature |
|---|---------|
| 1 | Add Passenger |
| 2 | Add Flight |
| 3 | Create Reservation |
| 4 | Search Reservation by Ticket ID |
| 5 | Update Reservation Seat |
| 6 | Delete Reservation |
| 7 | Undo Last Deletion |
| 8 | View All Reservations |
| 9 | View All Passengers |
| 10 | View All Flights |
| 11 | Delete Flight |
| 12 | Delete Passenger |
| 13 | View Deleted Tickets (history) |
| 14 | Search Deleted Tickets by Ticket ID |

---

## Project Structure

```
airplane.ticket.reservation/
│
├── AirplaneTicketReservation.java   # Main entry point
├── SimpleGUI.java                   # Swing GUI (JFrame)
│
├── Passenger.java                   # Passenger data model
├── Flight.java                      # Flight data model
├── Ticket.java                      # Ticket data model
│
├── PassengerManager.java            # Manages passengers (ArrayList)
├── FlightManager.java               # Manages flights (ArrayList)
├── ReservationSystem.java           # Core system logic
│
├── LinkedList.java                  # Custom singly linked list for reservations
├── Node.java                        # Node class for the linked list
└── Stack.java                       # Custom array-based stack for undo
```

---

## Data Structures Used

### 🔗 Custom Linked List (`LinkedList.java`)
Used to store active reservations. Supports:
- `add(Ticket)` — append to end
- `search(ticketId)` — linear search
- `delete(ticketId)` — unlink node by ID
- `update(ticketId, newSeat)` — update seat in place
- `printAll()` — traverse and display all tickets

### 📚 Custom Stack (`Stack.java`)
Used to implement the **undo delete** feature. Stores deleted tickets in LIFO order. Supports:
- `push(Ticket)` — save deleted ticket
- `pop()` — restore last deleted ticket
- `searchByTicketId(id)` — scan stack for a ticket
- `display()` — show all deleted tickets (newest first)

---

## Class Descriptions

### `Passenger`
Holds passenger information: ID, name, phone, and email. Includes full getters, setters, and a formatted `toString()`.

### `Flight`
Represents a flight with number, source, destination, date, and seat availability. Contains `reserveSeat()` and `cancelSeat()` methods that automatically manage `availableSeats`.

### `Ticket`
Links a `Passenger` to a `Flight` along with a unique ticket ID and seat number. Acts as the core reservation record.

### `PassengerManager`
Manages a list of passengers using `ArrayList`. Provides add, find, delete, and print operations.

### `FlightManager`
Manages a list of flights using `ArrayList`. Provides add, find, delete, and print operations.

### `ReservationSystem`
The central controller that wires everything together. Delegates to `PassengerManager`, `FlightManager`, `LinkedList`, and `Stack` to perform all reservation operations.

### `SimpleGUI`
The Swing-based graphical interface. Displays buttons for all 14 features and opens pop-up dialogs/tables for data entry and viewing.

### `Node`
A linked list node holding a `Ticket` and a `next` pointer.

---

## Getting Started

### Prerequisites
- Java Development Kit (JDK) **8 or higher**
- Any Java IDE (NetBeans, IntelliJ IDEA, Eclipse) or command-line `javac`

### Running in NetBeans
1. Open NetBeans and select **File → Open Project**.
2. Navigate to the project folder and open it.
3. Right-click the project → **Run**.

### Running from Command Line
```bash
# Compile all source files
javac -d out src/airplane/ticket/reservation/*.java

# Run the main class
java -cp out airplane.ticket.reservation.AirplaneTicketReservation
```

---

## How to Use

### 1. Add a Passenger
Click **"1. Add Passenger"** and fill in the Passenger ID, name, phone, and email in the prompted dialogs.

### 2. Add a Flight
Click **"2. Add Flight"** and enter the flight number, source city, destination city, date, and total seats.

### 3. Create a Reservation
Click **"3. Create Reservation"** and provide a Ticket ID, an existing Passenger ID, an existing Flight Number, and a seat number.
> ⚠️ Both the passenger and flight must exist before creating a reservation.

### 4. Delete & Undo
- Click **"6. Delete Reservation"** and enter the Ticket ID.
- Click **"7. Undo Delete"** to restore the last deleted reservation.

### 5. View Tables
Buttons 8, 9, and 10 open separate windows displaying all reservations, passengers, and flights in table format.

### 6. Deleted Ticket History
- **"13. View Deleted Tickets"** shows all deleted tickets in a table (most recently deleted first).
- **"14. Search Deleted Ticket"** lets you look up a specific deleted ticket by ID.

---

## Requirements

- Java SE 8+
- Swing (included in the standard JDK — no extra dependencies needed)

---

## Author

Developed as a Java data structures project demonstrating the practical use of custom **Linked Lists** and **Stacks** in a real-world reservation management context.
