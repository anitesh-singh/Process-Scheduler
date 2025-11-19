# Process Scheduling Algorithms in C++

An implementation of various **CPU Process Scheduling Algorithms** in C++.  
This project demonstrates how different scheduling policies impact waiting time, turnaround time, and overall system performance.

---

## 📌 **Algorithms Implemented**
- **First Come First Serve (FCFS)**
- **Round Robin (RR)** with variable time quantum
- **Shortest Job Next (SJN)** – Non-preemptive
- **Shortest Remaining Time (SRT)** – Preemptive
- **Highest Response Ratio Next (HRRN)**
- **Aging Scheduler** (Xinu-style starvation prevention)

---

## 📖 **Overview**

### **1. First Come First Serve (FCFS)**
FCFS schedules processes in the order they arrive.  
- Non-preemptive  
- Simple but may cause long waiting times for short processes  
- Commonly used in batch systems  

---

### **2. Round Robin (RR) — Variable Time Quantum**
Processes get CPU time in equal slices, but the **quantum is adjustable**.  
- Preemptive  
- Avoids starvation  
- Better response time for interactive systems  

---

### **3. Shortest Job Next (SJN)**
Executes the process with the smallest burst time next.  
- Non-preemptive  
- Minimizes average waiting time  
- Short processes may cause starvation for long ones  

---

### **4. Shortest Remaining Time (SRT)**
Preemptive version of SJN.  
- The CPU switches if a newly arrived process has a shorter remaining burst time  
- Adapts dynamically  
- Minimizes waiting time  

---

### **5. Highest Response Ratio Next (HRRN)**
Selects process with the highest **Response Ratio**:

.
