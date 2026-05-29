## 📊 Codeforces Profile Analyzer
A complete Data Science and Analytics dashboard built to extract, process, and visualize competitive programming performance using the live Codeforces API.

This project bypasses standard vanity metrics and dives deep into user submission data to find actionable insights, such as topic mastery, difficulty plateaus, and overall accuracy.

## 🚀 Features
1. Live API Integration: Fetches real-time JSON submission data directly from the official Codeforces REST API.

2. Advanced Data Cleaning: Utilizes Pandas to flatten nested JSON structures, explode array-based tags (e.g., ['math', 'greedy']), and   handle missing data (like unrated Gym problems).

3. Automated Visualizations: Generates high-quality, presentation-ready charts using Matplotlib:

   a. Top Solved Topics (Horizontal Bar Chart)

   b. Problem Rating Distribution (Bell Curve / Line Chart)

   c. Submission Verdict Analysis (Error Tracking)

   d. Solved Problems by Index (A, B, C, etc.)

## 🛠️ Tech Stack
1. Python 3.x

2. Pandas: For vectorized data manipulation, .explode(), and advanced grouping.

3. Matplotlib & NumPy: For generating custom, labeled dashboards and handling numerical arrays.

4. Requests: For handling HTTP GET requests to the API.

5. Jupyter Notebook: For interactive, cell-by-cell data exploration.

## How to run locally
1. Move to desired directory where you want to save the files. 
2. Clone the repository:
   bash: (1) git clone https://github.com/yourusername/CODEFORCES-HANDLE-ANALYSIS.git
         (2) cd CODEFORCES-HANDLE-ANALYSIS.git 
3. Install the required libraries:
    pip install pandas numpy matplotlib requests
4. Launch jupyter notebook:
    jupyter notebook source_code.ipynb
5. Analyze any profile:
   Open the notebook, and run the notebook. Enter a valid Codeforces username when asked to enter, and click "Run All" to instantly generate a custom report!