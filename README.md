# Ultimate AI Mentor 🧠💻

When stuck on a LeetCode problem, the only options are: give up and read the solution, or use an AI tool that immediately gives the full answer. Both kill the learning. There was no tool that acted like an actual interviewer — giving progressive hints, asking you to explain your approach, and pushing you to think rather than copy.

**Ultimate AI Mentor** changes that. It is a Chrome Extension designed to act as your personal FAANG interviewer right inside LeetCode.

---

## 👥 Target Users
* **CS students** preparing for placement interviews.
* **Developers** grinding LeetCode for FAANG interviews.
* **Anyone** who wants to practice DSA without the temptation of seeing solutions immediately.

---

## 🚀 Features & User Interface

### 1. Plan Phase 💡
Focuses on clarifying the problem and planning your approach. Get structured, progressive hints, complexity expectations, or ask to explain the question in simple terms without revealing the answer.

<img src="assets/plan_tab.png" width="380" alt="Plan Tab">

* **Test my Approach**: Write or speak your proposed solution and get feedback on correctness.
* **Hint 1, 2, 3**: Progressive, step-by-step hints (subtle approach -> data structure helper -> full solution outline).
* **Expected Complexity**: Check target time and space complexities.
* **Explain the Question**: Break down the description into plain English.
* **Clarify Doubt**: Get targeted answers to specific doubts.

---

### 2. Debug Phase 🔍
Helpful when your code is failing test cases or you want to verify edge cases.

<img src="assets/debug_tab.png" width="380" alt="Debug Tab">

* **Predict Edge Cases**: Generate exactly 3 edge cases tailored to your code.
* **Visual Dry-Run**: Walk through execution steps for custom test cases.
* **Where my code fails?**: Find logical errors and get boundary-condition suggestions.

---

### 3. Review Phase 📈
Refines and reviews your working solution.

<img src="assets/review_tab.png" width="380" alt="Review Tab">

* **Suggest Optimizations**: Up to 2 meaningful algorithmic or clean-code improvements.
* **Real-World System Design**: Learn how this algorithm relates to production systems (e.g., Redis, load balancers).
* **Analyze Complexity**: Compare your code's time/space complexity with the optimal solution.
* **Roast My Code**: Get a humorous but insightful critique of your code quality.

---

### 4. Deep Focus Mode 🎯
Enter an immersive, simulated interview environment to keep you focused on the problem.

![Focus Mode Prompt](assets/focus_mode_prompt.png)
![Focus Mode Simulator](assets/focus_mode_simulator.png)

---

## 🛠️ Installation & Setup

1. Clone or download this repository:
   ```bash
   git clone https://github.com/Tarun-240/Ultimate-AI-Mentor.git
   ```
2. Open Chrome and navigate to `chrome://extensions/`.
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the extension directory.
5. Setup your Gemini API Key in [background.js](file:///Users/tarunsai/Downloads/SUS4/background.js):
   ```javascript
   const GEMINI_API_KEY = "YOUR_API_KEY";
   ```
