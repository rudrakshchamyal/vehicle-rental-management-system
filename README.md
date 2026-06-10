# 🚗 Advanced Vehicle Rental Management System

A robust, console-based enterprise application built in **Modern C++ (C++17/20)** designed to handle fleet logistics, customer relationships, real-time transaction mapping, and persistent data warehousing. 

This project goes beyond basic programming constructs to implement production-grade memory safety, optimized STL container data structures, and object-oriented software engineering principles.

---

## 🛠️ Key Technical Implementations

### 1. Modern Memory Management & Safety
* **Zero Naked Pointers:** Implements RAII practices using standard smart pointers (`std::unique_ptr` and `std::shared_ptr`) to manage lifecycle allocation for the fleet inventory and rental tracking vectors, completely eliminating memory leaks.
* **Rule of Five Compliance:** Explicitly manages vehicle duplication risks by disabling copy constructors (`Vehicle(const Vehicle&) = delete`) and copy assignments while allowing standard safe move semantics.

### 2. High-Performance Architecture & Algorithmics
* **Optimized O(1) Lookups:** Utilizes a `std::map<std::string, std::shared_ptr<Customer>>` for instant runtime customer data matching via driver's license numbers instead of linear array tracking.
* **Functional STL Operations:** Replaces nested procedural loops with expressive modern algorithms (`std::find_if`, `std::count_if`) coupled with custom inline lambda functions for fast search querying.

### 3. Advanced Object-Oriented Programming (OOP)
* **Multiple Inheritance:** Features a hybrid design where specialized vehicle nodes (e.g., `CamperVan`) inherit cleanly from both the `Vehicle` base class and a `LivingAccommodation` utility framework.
* **Runtime Polymorphism:** Uses pure virtual functions (`calculateRentalCost()`, `serialize()`) to dynamically determine pricing structures, flat insurance overheads, or multi-week scale discounts across distinct sub-classes at runtime.
* **Encapsulation & Data Hiding:** Implements granular validation helper modules to safeguard processing inputs (`getValidInt()`, `getValidFloat()`) against system buffer crashes or terminal data injection errors.

### 4. Data Persistence Layer
* **Custom Serialization Engine:** Formats full operational system snapshots into distinct text-stream tables (`fleet_data.txt`, `customer_data.txt`, `rental_history.txt`) allowing the engine to preserve business state, financial statistics, and loyalty indicators seamlessly across reboots.

---

## 💻 System Preview

```text
╔════════════════════════════════════════════════════════════════════════════════╗
║              🚗 VEHICLE RENTAL MANAGEMENT SYSTEM 🚗                            ║
╚════════════════════════════════════════════════════════════════════════════════╝
 1. View Fleet Inventory
 2. View Registered Customers
 3. View Rental Records
 4. View Business Statistics
 ...
