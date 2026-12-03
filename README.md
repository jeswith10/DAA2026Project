# 🚚 Algorithm Explorer – Smart Cargo Packing (0/1 Knapsack)

An interactive web-based algorithm visualization platform that solves the real-world **Cargo Packing Optimization Problem** using four different algorithmic approaches.

## 📌 Project Overview

Algorithm Explorer helps users find the most valuable combination of packages that can be loaded into a delivery truck without exceeding its maximum weight capacity.

Each package has:
- Package Name
- Weight (kg)
- Value (₹)

The application compares four algorithms and displays their results, execution time, operations count, weight utilization, and optimality.

## 🎯 Objectives

- Understand the 0/1 Knapsack problem.
- Visualize different algorithmic approaches.
- Compare algorithm performance.
- Identify optimal cargo combinations.
- Demonstrate real-world applications of optimization algorithms.

## ⚙️ Algorithms Implemented

| Algorithm | Time Complexity | Space Complexity | Optimality |
|---|---|---|---|
| Brute Force | O(2ⁿ) | O(n) | Guaranteed Optimal |
| Greedy Heuristic | O(n log n) | O(n) | May be Suboptimal |
| Dynamic Programming | O(n × W) | O(n × W) | Guaranteed Optimal |
| Branch & Bound | O(2ⁿ) worst case | O(n) | Guaranteed Optimal |

## ✨ Features

- Interactive and responsive user interface.
- Three predefined cargo datasets.
- Custom truck capacity configuration.
- Add, edit, and delete packages.
- Input validation.
- Run all four algorithms simultaneously.
- Step-by-step algorithm explanations.
- Dynamic Programming table visualization.
- Greedy decision analysis.
- Branch & Bound pruning analysis.
- Side-by-side performance comparison.
- Execution time and operations tracking.
- Optimal solution identification.

## 🛠️ Technologies Used

- **HTML5** – Web page structure.
- **CSS3** – Styling and layout.
- **JavaScript (Vanilla JS)** – Algorithm implementation and interactivity.
- **Tailwind CSS** – Responsive UI styling.
- **Google Fonts** – Inter and JetBrains Mono.

## 📂 Project Structure

```text
Algorithm-Explorer/
│
├── index.html
└── README.md
```

The current implementation is a single-file application containing HTML, CSS, and JavaScript.

## 🚀 Installation & Execution

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project Folder

```bash
cd Algorithm-Explorer
```

### Step 3: Run the Application

Open `index.html` in your web browser.

Alternatively, use the VS Code Live Server extension.

No backend or database installation is required.

## 📊 How to Use

1. Open the Algorithm Explorer application.
2. Select a predefined cargo scenario or enter your own packages.
3. Set the maximum truck capacity.
4. Add, edit, or delete packages.
5. Click **Run All 4 Algorithms**.
6. Explore each algorithm using the tabs.
7. Compare the results in the comparison table.
8. Identify which algorithms produce the optimal solution.

## 🌍 Real-World Applications

- E-commerce delivery optimization.
- Air cargo loading.
- Warehouse resource allocation.
- Cloud server resource scheduling.
- Capital budgeting.
- Transportation and logistics management.

## 🧠 Key Learning Outcomes

- Understanding the 0/1 Knapsack problem.
- Applying recursion and backtracking.
- Learning greedy algorithms.
- Implementing dynamic programming.
- Understanding Branch & Bound optimization.
- Comparing time and space complexity.
- Analyzing algorithm performance.

## 🔮 Future Enhancements

- Backend integration.
- Database connectivity.
- User authentication.
- Saving previous algorithm results.
- Advanced charts and performance analytics.
- Exporting comparison reports as PDF.

## 👨‍💻 Author

**Jeswith venkata sai Palagiri**

** mlakshman**

B.Tech – Computer Science and Engineering

GitHub: [@jeswith10](https://github.com/jeswith10)

LinkedIn: [Jeswith Palagiri](https://linkedin.com/in/jeswith-palagiri-497681405/)

## 📜 License

This project is developed for educational and academic purposes.
