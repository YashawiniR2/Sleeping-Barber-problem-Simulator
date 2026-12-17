# 💈 Sleeping Barber Problem Simulator

An interactive, dark-mode **Operating Systems** visualization and simulator demonstrating the classic **Sleeping Barber Problem** using semaphores and mutexes. Built as a simulation project for the **OSPP** course.

🔗 **Live Demo:** [sleeping-barber-problem-simulator.netlify.app](https://sleeping-barber-problem-simulator.netlify.app)

---

## 📌 Overview

The Sleeping Barber Problem is a classic inter-process communication and synchronization problem in operating systems. It illustrates the challenges of coordinating multiple concurrent threads (**barber** and **customers**) sharing a limited resource (**waiting room chairs**) without causing **race conditions** or **deadlocks**.

This web app uses a **learn → compare → simulate** approach so anyone can understand the theory and watch every `sem_wait()`, `sem_post()`, and mutex lock happen in real time.

---

## ✨ Features

- **Animated Terminal Preview:** A `barber@os:~` trace demonstrating customer arrivals, waiting room checks, and dropped customers.
- **Interactive Learning Section:**
  - Core arrival/departure rules summary.
  - Breakdown of the three synchronization primitives (`customers`, `barbers`, `mutex`).
  - Side-by-side comparison of **Busy Waiting vs. Blocking Semaphores**.
  - Live-highlighted pseudocode for both `Barber()` and `Customer()` threads.
- **Real-Time Visual Simulator:**
  - Configurable waiting room chairs (`1–6`) and haircut speed (`1s–5s`).
  - **+ Spawn Customer**, **Auto-Run**, and **Reset** controls.
  - Live KPI strip tracking `freeSeats`, `customers`, `barbers`, `mutex` state (`LOCKED` / `UNLOCKED`), and **Served / Dropped** counts.
  - Animated barbershop canvas with sleeping/cutting states, progress bar, and dropped-customer alerts.
  - Timestamped execution log terminal.
- **OS Significance:** Connects the problem to real-world **thread pools**, **bounded buffers**, **load shedding**, and `O(1)` semaphore operations.

---

## 🧠 Synchronization Primitives Used

| Primitive | Type | Initial Value | Purpose |
| :--- | :--- | :---: | :--- |
| `customers` | Counting Semaphore | `0` | Tracks waiting customers; puts the barber thread to sleep when `0`. |
| `barbers` | Semaphore | `0` | Signals a waiting customer when the barber is ready. |
| `mutex` | Binary Semaphore / Lock | `1` | Protects the shared `freeSeats` counter from race conditions. |

---

## 🛠️ Tech Stack

- **HTML5**
- **CSS3** (Custom Emerald-Obsidian Dark Theme & Responsive Layout)
- **Vanilla JavaScript** (Single self-contained `index.html`, zero external build steps)
- **Hosting:** Deployed via **Netlify**

---

## 🚀 Run Locally

Since the entire project is self-contained in a single file:

1. Clone or download this repository:
   ```bash
   git clone [https://github.com/YashawiniR2/Sleeping-Barber-problem-Simulator.git](https://github.com/YashawiniR2/Sleeping-Barber-problem-Simulator.git)
