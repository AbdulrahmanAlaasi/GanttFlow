<div align="center">

# 📊 GanttFlow

**A sleek, zero-dependency Gantt chart creator — built right in your browser.**

[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![No Dependencies](https://img.shields.io/badge/Dependencies-None-success)](gantt.html)

![GanttFlow Preview](preview.png)

</div>

---

## 💡 About

I built **GanttFlow** because I couldn't find a single good, simple tool that would let me quickly create a Gantt chart for my projects. Every existing option was either bloated, locked behind a paywall, or required signing up for some SaaS. I just wanted to visually plan my tasks, see dependencies, and track progress — so I made it myself. And it made my life a whole lot easier.

GanttFlow is a **single-file**, fully client-side Gantt chart application. No frameworks, no build steps, no backend — just open the HTML file in your browser and start planning.

---

## ✨ Features

- **Zero Dependencies** — Single HTML file, no npm, no build tools, no server required
- **Interactive Timeline** — Dynamic Gantt chart with gradient bars, milestones (◆), and dependency arrows
- **Task Management** — Add, delete, and cycle task status (Not Started → In Progress → Done)
- **Section Grouping** — Organize tasks under collapsible section headers for clarity
- **Dependency Tracking** — Define task dependencies with automatic SVG arrow rendering
- **Zoom Controls** — Zoom in/out or fit-to-view with adaptive tick intervals (daily → weekly → monthly)
- **Today Marker** — Toggleable today line for quick orientation on the timeline
- **Column Visibility** — Show/hide ID, status, and dependency columns via dropdown
- **Resizable Panel** — Drag the left panel handle to resize the task list
- **Rich Tooltips** — Hover over bars/milestones for task details, dates, dependencies, and status
- **Status Color Coding** — Blue (Not Started), Orange (In Progress), Green (Done) with matching bar gradients
- **Dark Theme** — Premium dark UI with carefully tuned color palette
- **Scroll Sync** — Task list and chart body scroll in perfect sync
- **Sample Data** — Ships with pre-loaded sample project to demo all features instantly

---

## 📁 Project Structure

```
GanttFlow/
├── gantt.html      # The entire application (HTML + CSS + JS)
├── preview.png     # Preview screenshot
├── README.md       # This file
├── LICENSE          # MIT License
└── .gitignore       # Git ignore rules
```

---

## 🛠️ Tech Stack

| Technology   | Usage                                      |
| ------------ | ------------------------------------------ |
| **HTML5**    | Semantic structure & layout                |
| **CSS3**     | Dark theme, gradients, transitions, grid   |
| **JavaScript** | DOM manipulation, state management, SVG  |
| **SVG**      | Dependency arrows with markers             |

> **No frameworks. No libraries. No build step.** Just vanilla web technologies.

---

## 🚀 Getting Started

### Prerequisites

All you need is a modern web browser (Chrome, Firefox, Edge, Safari).

### Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/AbdulrahmanAlaasi/GanttFlow.git
   cd GanttFlow
   ```

2. **Open the app:**

   Simply double-click `gantt.html` or open it in your browser:

   ```bash
   # macOS
   open gantt.html

   # Windows
   start gantt.html

   # Linux
   xdg-open gantt.html
   ```

That's it. No `npm install`, no `docker compose`, no environment variables. Just open and go.

---

## 📜 Available Actions

| Action              | How To                                                    |
| ------------------- | --------------------------------------------------------- |
| **Add a Task**      | Fill in the top toolbar fields and click **＋ Add**       |
| **Add a Section**   | Type a name and click **§ Section**                       |
| **Cycle Status**    | Click a task name, status badge, or bar in the chart      |
| **Delete a Task**   | Click the **×** button next to the task                   |
| **Set Dependency**  | Select a predecessor from the "Depends On" dropdown       |
| **Mark Milestone**  | Check the "Milestone" checkbox before adding a task       |
| **Zoom In/Out**     | Use the **🔍＋** / **🔍－** buttons in the toolbar        |
| **Fit to View**     | Click **⊡ Fit** to auto-zoom to see all tasks            |
| **Toggle Today**    | Click **📍 Today** to show/hide the today marker line     |
| **Toggle Columns**  | Click **⊞ Columns** to show/hide ID, Status, Dependency  |
| **Resize Panel**    | Drag the left edge of the chart to resize the task panel  |

---

## 🤝 Contributing

Contributions are welcome! If you have ideas for improvements or find a bug:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Ideas for Contributions

- Export to PNG / PDF
- Import/export JSON project data
- LocalStorage persistence
- Drag-and-drop task reordering
- Critical path highlighting
- Dark/light theme toggle

---

## 👤 Author

**Abdulrahman Alaasi**

- GitHub: [@AbdulrahmanAlaasi](https://github.com/AbdulrahmanAlaasi)

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Built with ❤️ because the world needed a better Gantt chart tool.**

</div>
