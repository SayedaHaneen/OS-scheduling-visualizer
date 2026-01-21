
# 🖥️ OS Algorithm Scheduler Simulator

> A web-based **Operating System Scheduling Algorithms Simulator** built with **React.js** that **compares multiple CPU scheduling algorithms and identifies the most efficient one for given processes**.

---

## 📖 Description

The **OS Algorithm Scheduler Simulator** is an educational web application designed to help students understand and analyze **CPU scheduling algorithms**.

Users can input process details, visualize scheduling using **Gantt Charts**, and **compare algorithm performance**.  
At the end of the comparison, the system helps determine **which scheduling algorithm performs best for the given set of processes**.

This makes the project useful not only for visualization but also for **decision-making and performance evaluation**.

---

## ✨ Key Features

- ⚙️ Dynamic process input  
- 📊 Gantt Chart visualization for each algorithm  
- 🔁 Comparison of multiple scheduling algorithms  
- 📈 Performance evaluation (waiting & turnaround time)  
- 🏆 **Identifies the most efficient algorithm for the given processes**  
- 🧭 Clean and user-friendly interface  

---

## 🧠 Algorithms Supported

- First Come First Serve (FCFS)  
- Shortest Job First (SJF)  
- Priority Scheduling  
- Round Robin  

---

## 🛠️ Technologies Used

- ⚛️ React.js  
- 🧭 React Router DOM  
- 🟨 JavaScript (ES6)  
- 🎨 CSS  
- 📦 Node.js & npm  

---

## ▶️ How to Run the Project (Local Setup)

### Prerequisites
- Node.js (LTS recommended)
- npm

### Steps

1. Open the project folder containing `package.json`

2. Install dependencies:

   bash
   npm install


3. Start the development server:

   bash
   npm start
  

4. Open the application in your browser:


   http://localhost:3000/
 



## 🎮 How the Comparison Works

1. The user enters process details
2. The simulator runs **all selected scheduling algorithms**
3. Each algorithm generates its own Gantt Chart
4. Average Waiting Time and Turnaround Time are calculated
5. **The algorithm with the best overall performance is highlighted as the most efficient**

> ⚠️ Note:
> There is **no universally best scheduling algorithm**.
> The best algorithm depends on **process characteristics** such as burst time, arrival time, and priority.



## 📂 Project Structure

```text
OS_ALGO_SCHEDULAR_SIMULATOR/
├── public/
├── src/
│   ├── components/
│   ├── App.js
│   └── index.js
├── package.json
└── README.md
```
## 🚀 Future Enhancements

- **Automatic Algorithm Recommendation**  
  Suggests the best scheduling algorithm based on process workload.

- **Real-time Comparison Charts**  
  Dynamic charts for turnaround time, waiting time, and response time.

- **Export Results as PDF**  
  Download simulation and comparison results for reports.

- **Dark Mode Interface**  
  Improved UI experience with light/dark theme support.
👩‍💻 Author

Sayeda Haneen
Computer Science Student | Operating Systems Enthusiast

📜 License

This project is open-source and intended for educational and academic use.

⭐ If you find this project useful, consider starring the repository!
