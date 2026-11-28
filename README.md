# F1 Singapore Grand Prix Data Analysis

**Course:** Data Science (IDS2026) – Group Project  
**Institution:** University of Tartu  
**Author:** Karl Jaan Rahula  

---

## Project Context & Goals

This repository contains the data science project for the Data Science course focused on analyzing lap timing and telemetry data from the Formula 1 Singapore Grand Prix using the FastF1 API.

### Project Goals

* **Goal 1: Impact of Mercedes upgrades.** Analyze the telemetry of Mercedes drivers using different aerodynamic/spec upgrades during the Singapore GP to quantify how car performance differ between specifications.
* **Goal 2: Mercedes Engine Performance across teams.** Four out of ten teams use Mercedes power units. By isolating engine performance, we evaluate which telemetry details create performance gaps between these teams.
* **Goal 3: Red Bull drivers driving style.** Compare telemetry between Red Bull drivers to analyze how individual driving styles affect lap times on a street circuit.

---

## Repository Structure

```text
├── Course notebooks/
│   ├── HM7/                      # Course Project Homework 1 deliverables & CRISP-DM notebooks
│   │   └── IDS2026_HW07/
│   └── Project Notebooks/
│       └── The_testing_notebook.ipynb  # Main experimental and data preparation notebook
├── docs/
│   └── Outside variables/
│       └── FIA documents/         # Official FIA technical submissions & event documents
├── .gitignore                    # Standard Git ignore configuration
└── README.md                     # Project documentation and guide
```
---

## How to recreate this project?

### Analytical Approach
1. **Set clear goals:** Pick a specific question or topic you want to investigate in Formula 1.
2. **Collect context, not just API numbers:** Relying solely on raw API data is lazy. Gather official FIA technical documents and race weekend news to understand *why* something is happening on track.
3. **Solve the problem with data:** Identify which specific telemetry metrics best isolate the variables you care about to prove or disprove your hypothesis.
4. **Present your findings:** Visualize the results clearly and turn the data into a valuable learning moment.
