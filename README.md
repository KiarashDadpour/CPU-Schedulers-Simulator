# 🖥️ CPU Scheduling Algorithms Simulator

A GUI application for simulating and visualizing classic CPU scheduling algorithms, with interactive Gantt charts and per-process performance metrics. Built as an Operating Systems course project to make the behavior of each scheduler easy to see and compare.


<!-- Add more badges (license, GUI framework, etc.) if you like -->

<!-- Add a screenshot or GIF of the app here, e.g.:
![Screenshot](Info/screenshot.png)
-->

---

## 📑 Table of Contents

- [Features](#-features)
- [Supported Algorithms](#-supported-algorithms)
- [Performance Metrics](#-performance-metrics)
- [Getting Started](#-getting-started)
- [Usage](#-usage)
- [Docker](#-docker)
- [Project Structure](#-project-structure)
- [Authors](#-authors)

---

## ✨ Features

- Eight scheduling algorithms, split into **preemptive** and **non-preemptive** groups
- Simple input interface for process details
- Dynamic **Gantt chart** that shows the execution order over time
- Automatic calculation of waiting, turnaround, and response times
- Configurable **context switch time** and **time quantum**
- Docker support for running without a local Python setup

---

## ⚙️ Supported Algorithms

| Type | Algorithm | Abbreviation | Extra input |
|------|-----------|:------------:|-------------|
| Non-preemptive | First-Come, First-Served | FCFS | — |
| Non-preemptive | Shortest Process Next | SPN | — |
| Non-preemptive | Highest Response Ratio Next | HRRN | — |
| Non-preemptive | Non-Preemptive Priority | NPP | Priority |
| Preemptive | Round Robin | RR | Time quantum |
| Preemptive | Shortest Remaining Time First | SRTF | Time quantum |
| Preemptive | Multi-Level Feedback Queue | MLFQ | Time quantum |
| Preemptive | Preemptive Priority | PP | Priority |

---

## 📊 Performance Metrics

| Metric | Meaning |
|--------|---------|
| **Waiting Time (WT)** | Total time a process spends in the ready queue |
| **Turnaround Time (TT)** | Time from arrival to completion |
| **Response Time (RT)** | Time from arrival to first execution |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- `pip`

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/KiarashDadpour/CPU-Schedulers-Simulator.git
cd CPU-Schedulers-Simulator

# 2. (Recommended) create a virtual environment
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt
```

### Run

```bash
python "final code.py"
```

---

## 💻 Usage

1. **Launch** the application.
2. **Choose the algorithm type** using the *Pre-emptive* or *Non pre-emptive* tab, then select a specific algorithm.
3. **Enter process details:**
   - Number of processes
   - Arrival times (AT)
   - CPU burst times (CBT)
   - Context switch time
   - Quantum time (RR, SRTF, MLFQ)
   - Priorities (priority scheduling)
4. Click **Draw Plot** to see the Gantt chart and the calculated metrics.

### Example

| Process | Arrival Time | Burst Time |
|:-------:|:------------:|:----------:|
| P1 | 0 | 5 |
| P2 | 1 | 3 |
| P3 | 2 | 8 |

Running these through different algorithms (e.g., FCFS vs. SPN vs. RR) shows how the execution order and the average waiting time change.

---

## 🐳 Docker

```bash
# Build the image
docker build -t cpu-schedulers .

# Run the container
docker run -it --rm cpu-schedulers
```

> **Note:** Because this is a GUI application, running inside a container may require extra display configuration (e.g., an X server on Linux, or VcXsrv / WSLg on Windows).

---

## 📁 Project Structure

```
CPU-Schedulers-Simulator/
├── FCFS/                    # First-Come, First-Served
├── SPN/                     # Shortest Process Next
├── HRRN/                    # Highest Response Ratio Next
├── NonPreemptive-Priority/  # Non-preemptive priority scheduling
├── Preemptive-Priority/     # Preemptive priority scheduling
├── RR/                      # Round Robin
├── SRTF/                    # Shortest Remaining Time First
├── MLFQ/                    # Multi-Level Feedback Queue
├── interface/               # GUI components
├── Info/                    # Additional project info / assets
├── final code.py            # Main entry point
├── requirements.txt         # Python dependencies
├── Dockerfile               # Container setup
└── README.md
```

---

## 👥 Authors

- **Kiarash Dadpour** 
- **Parnian Pourjafari**
- **Asal Mahmodi Nejad**


