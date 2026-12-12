# 📋 Digital Complaint Registration and Tracking System

### A C Programming Mini Project

A simple, menu-driven complaint management application developed using **C Programming**. It helps users register, view, search, update, and delete complaints while maintaining unique complaint IDs and tracking their current status.

---

## 📌 Project Overview

The Digital Complaint Registration and Tracking System is designed to simplify complaint record management. Instead of maintaining complaints manually, this application provides an organized offline system to store and manage complaint details.

Each complaint is assigned a unique ID, making it easier to identify and retrieve records whenever required.

## 🎯 Objectives

- Simplify complaint registration and management.
- Generate unique complaint IDs automatically.
- Maintain organized complaint records.
- Track complaint progress through status updates.
- Store complaint information permanently using file handling.
- Demonstrate fundamental C programming concepts.

## ✨ Features

1. **Register Complaint** – Add new complaints with personal and complaint details.
2. **View Complaints** – Display all registered complaints.
3. **Search Complaint** – Find complaints using their unique ID.
4. **Update Complaint** – Modify complaint details and status.
5. **Delete Complaint** – Remove selected complaint records.
6. **Complaint Statistics** – View total complaints and status-wise counts.
7. **Save and Exit** – Save records and safely close the application.

## 🔄 Complaint Status

Complaints are maintained under three status categories:

- 🟡 Pending
- 🔵 Processing
- 🟢 Resolved

## 🛠️ Technologies Used

- **Programming Language:** C
- **IDE:** Dev-C++
- **Compiler:** GCC / MinGW
- **Libraries:** stdio.h, stdlib.h, string.h, errno.h

## 💡 C Programming Concepts

- Structures
- Functions
- Pointers
- Arrays and Strings
- Dynamic Memory Allocation
- File Handling
- Conditional Statements
- Loops
- Input Validation

## 💾 Data Storage

The application uses two local files:

- `complaints.dat` – Stores complaint records.
- `nextid.dat` – Maintains the next sequential complaint ID.

Complaint records are preserved between program executions.

## ▶️ How to Run

**Step 1:** Clone this repository.

```bash
git clone <your-repository-link>
```

**Step 2:** Open the project folder.

**Step 3:** Compile the C source file using GCC.

```bash
gcc
