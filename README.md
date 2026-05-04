<div align="center">

# CodeFlow

### Visualize Your Codebase Architecture in Seconds

**Zero setup. No installation. Just paste a GitHub URL.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

<img src="./screenshot.png" alt="CodeFlow Screenshot" width="100%"/>

</div>

---

## 🌟 What is CodeFlow? (A Layman's Explanation)

Imagine trying to understand a massive city without a map. That's what developers face every day when they look at a new codebase. **CodeFlow** is like Google Maps for your code. 

Whether you're a non-technical manager wanting to see how complex a project is, or a developer trying to figure out where to start, CodeFlow turns thousands of lines of text into a beautiful, interactive, visual map. You simply give it a link to a GitHub project or drag-and-drop a folder from your computer, and it instantly draws a picture of how everything is connected.

---

## 🚀 Key Features

*   **Interactive Dependency Graph:** See how your files connect at a glance. Click any node (file) to highlight what relies on it and what it relies on. Drag, zoom, and explore.
*   **Blast Radius Analysis:** *"If I change this file, what breaks?"* CodeFlow answers this instantly by showing you exactly which files would be affected by your changes.
*   **Code Ownership:** Know who owns what. See the top contributors for any file based on git history. Perfect for knowing who to ask for help.
*   **Security Scanner:** Automatically detects hardcoded secrets, API keys, SQL injection vulnerabilities, and debug statements.
*   **Pattern Detection:** Identifies software design patterns and anti-patterns (like "God Objects" that do too much).
*   **Health Score:** Get an instant A-F grade for the codebase based on dead code, complexity, and security issues.
*   **NEW - Size Visualization:** Color-code your architecture map based on file size (Lines of Code) to instantly spot bloated files that need splitting.

---

## 🎨 Visualization Modes

You can color your architecture map in several ways to gain different insights:

| Mode | What it shows |
|------|-------------|
| **Folder** | Colors files based on the directory they live in. Great for seeing structure. |
| **Layer** | Colors files based on architectural layer (UI, Services, Utils, etc.). |
| **Churn** | Colors files by commit frequency (hot spots). Shows where the most work is happening. |
| **Blast** | Colors files by impact when a specific file is selected. |
| **Size** | **[NEW]** Colors files by their total Lines of Code, highlighting large, complex files. |

---

## 🛠️ The Workflow: How It Works Under the Hood

When you paste a URL or drop a folder into CodeFlow, here is the exact workflow that happens entirely inside your web browser:

1.  **Ingestion:** The app securely talks to the GitHub API (or reads your local files) to get a list of all files in the project.
2.  **Parsing:** It uses advanced tree-sitter parsers to read the code and understand its structure (finding functions, imports, and variables).
3.  **Analysis:** It builds a massive web of relationships, figuring out exactly which file talks to which file. It also runs security checks and calculates complexity.
4.  **Rendering:** Using a visualization library called D3.js, it translates that mathematical web of connections into the beautiful, physics-based bubbles you see on the screen.

**All of this happens in milliseconds, right inside your browser.**

---

## 🙋‍♂️ Layman's Q&A

**Q: Wait, so I don't have to install anything?**
**A:** Exactly. CodeFlow is a single webpage (`index.html`). There is no backend server, no database, and no complicated setup. You just open the file in your browser (Chrome, Safari, Edge) and it works immediately.

**Q: Is my code safe? Does it upload my private files to the internet?**
**A:** Your code is 100% safe because **nothing is ever uploaded anywhere**. CodeFlow runs entirely locally on your machine. When you analyze a local folder, your browser reads the files directly from your hard drive. If you analyze a GitHub link, your browser downloads the files straight from GitHub. We have no servers to store your data even if we wanted to!

**Q: Why did you build this as a single file?**
**A:** Simplicity and longevity. Most modern web apps require downloading thousands of dependencies (via `npm`) that break over time. By putting everything into a single HTML file using CDN links, CodeFlow will still work perfectly 10 years from now without needing any updates or server maintenance.

**Q: What is a "Blast Radius"?**
**A:** Imagine throwing a rock into a pond. The splash affects everything nearby. In code, if you change one file, it can accidentally break other files that rely on it. The "Blast Radius" shows you exactly how far that "splash" will go before you even make the change.

**Q: I see a "Size" visualization mode. Why does size matter?**
**A:** In software, massive files (thousands of lines of code) are usually a bad sign. They are hard to read, hard to test, and prone to bugs. The Size mode helps you instantly spot these "giant" files so you can break them down into smaller, manageable pieces.

---

## 🤖 CodeFlow Card (GitHub Action)

You can even add CodeFlow to your own projects automatically! The repository includes a GitHub Action that drops an auto-updating SVG card on your README. It shows your health grade, scale, and fragility, and it recomputes every time you merge new code.

<p align="center">
  <img src="./card/examples/compact.svg" alt="CodeFlow card — compact style" width="100%" />
</p>

See the `card/` folder for setup instructions.

---

## 💻 Quick Start (Try it yourself)

You don't need any special software to run this code on your computer. 

1. **Clone or Download** this repository.
2. Open the folder on your computer.
3. Double-click **`index.html`** to open it in your web browser.
4. Paste a GitHub link or click "Open Folder" to analyze a local project!

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details. 
You are free to use, modify, and distribute this software however you see fit!

<div align="center">

**Built by developers, for everyone.**
*Stop guessing. Start seeing.*

</div>
