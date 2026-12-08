# DS_AIRWAY-SCHEDULER
# ✈️ Airport Runway Landing & Takeoff Scheduling System

## 📌 Project Overview

The **Airport Runway Landing & Takeoff Scheduling System** is a Java-based application that simulates airport runway operations using **Queue Data Structures**.

In real-world airports, multiple aircraft request permission to land and take off. Since runway availability is limited, an efficient scheduling mechanism is required to manage these requests.

This project implements two separate queues:
- **Landing Queue:** Manages aircraft waiting for landing.
- **Takeoff Queue:** Manages aircraft waiting for takeoff.

Landing operations are given higher priority over takeoff operations to simulate safety-oriented airport scheduling.

The application provides an interactive Graphical User Interface (GUI) developed using Java Swing.

## 🎯 Objectives

- Implement Queue data structures using Java.
- Manage landing and takeoff requests independently.
- Apply priority-based scheduling.
- Follow the FIFO (First In, First Out) principle.
- Develop an interactive GUI using Java Swing.
- Demonstrate the real-world applications of data structures.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java | Core programming language |
| Java Swing | Graphical User Interface |
| Queue | Managing flight requests |
| LinkedList | Queue implementation |
| ActionListeners | Handling user interactions |
| IntelliJ IDEA / Eclipse | Development environment |

## ⚙️ Key Features

### 1. Add Landing Flights
- Enter a flight number.
- Add the flight to the landing queue.
- Display the flight in the GUI.

### 2. Add Takeoff Flights
- Enter a flight number.
- Add the flight to the takeoff queue.
- Display the flight in the GUI.

### 3. Priority-Based Scheduling
- Landing flights are given priority over takeoff flights.
- The system checks the landing queue first.
- If the landing queue is empty, it processes the takeoff queue.

### 4. FIFO Scheduling
- Flights are processed in the order they arrive within their respective queues.
- The first aircraft added to a queue is the first one scheduled.

### 5. Interactive GUI
- Separate panels for landing and takeoff queues.
- Input fields for entering flight numbers.
- Buttons for adding flights and scheduling operations.
- Displays scheduling results through dialog boxes.

## 🧠 Data Structures & Concepts

**Queue (FIFO):**

A Queue follows the First In, First Out principle.

The two primary operations used are:

- `add()` – Inserts a flight into the queue.
- `poll()` – Removes and returns the first flight from the queue.

**LinkedList:**

Java's LinkedList is used to implement the Queue interface.

**Priority-Based Scheduling:**

The scheduler checks the landing queue before the takeoff queue, ensuring that landing requests are processed first.

### Scheduling Logic

```text
          Start
            |
            v
     Add Flight Requests
            |
            v
     Check Landing Queue
            |
       Is it Empty?
        /       \
      No         Yes
      |           |
      v           v
 Schedule      Check Takeoff
 Landing          Queue
 Flight             |
               Is it Empty?
                /      \
              No        Yes
              |          |
              v          v
           Schedule    No Flights
           Takeoff     Available
            Flight
              |
              v
             End
```

## 💻 How to Run the Project

### Prerequisites

- Java Development Kit (JDK 8 or above).
- Any Java IDE (IntelliJ IDEA, Eclipse, or NetBeans).

### Steps

**1. Clone the repository**

```bash
git clone <your-repository-url>
```

**2. Navigate to the project directory**

```bash
cd Airport-Runway-Scheduling
```

**3. Open the project**

Open the project in your preferred Java IDE.

**4. Run the application**

Locate `AirportScheduler.java` and execute its main method.

Alternatively, compile and run using the terminal (adjust the package path if necessary):

```bash
javac AirportScheduler.java
java AirportScheduler
```

## 📂 Project Structure

```text
Airport-Runway-Scheduling/
│
├── src/
│   └── Javapacpac/
│       └── AirportScheduler.java
│
├── README.md
└── Documentation/
    └── Project_Report.pdf
```


## OUTPUT 
<img width="740" height="493" alt="image" src="https://github.com/user-attachments/assets/d9e13a10-7e53-456c-a199-171055f77919" />

## ⏱️ Time Complexity

| Operation | Time Complexity |
|---|---|
| Add Landing Flight | O(1) |
| Add Takeoff Flight | O(1) |
| Remove Landing Flight | O(1) |
| Remove Takeoff Flight | O(1) |
| Check Queue Empty | O(1) |

## 🌍 Applications

- Airport traffic management simulations.
- Queue management systems.
- Hospital patient scheduling.
- Bus and train dispatch systems.
- Job scheduling systems.
- Educational demonstrations of data structures.

## ⚠️ Limitations

- Supports only one runway.
- Does not handle emergency landing requests.
- Does not validate flight numbers.
- Does not provide permanent data storage.
- Uses basic FIFO and landing-priority scheduling.
- Designed for educational purposes rather than actual airport operations.

## 🚀 Future Enhancements

- Introduce emergency landing priority.
- Support multiple runways.
- Add flight number validation.
- Implement database connectivity for persistent storage.
- Improve the GUI design.
- Introduce real-time flight status updates.

## 👩‍💻 Contributors

This project was collaboratively developed by:

- K. Harika
- **D. Rishika**
- P. Jahnavi
- G. Satwika

## 📑 Project Documentation

[📥 View / Download Project Report](DS_Project_AIRPORT.pdf)

## 🎓 Project Purpose

This project was developed as part of the Data Structures subject to demonstrate the practical implementation of Queue data structures and scheduling algorithms using Java.

---

⭐ If you find this project useful, feel free to explore and learn from it!
