# F1 Singapore Grand Prix Analysis

**Course:** Introduction to Data Science

**Institution:** University of Tartu

**Author:** Karl Jaan Rahula  

---

## Project Context & Goals

This repository contains the data science project for the Introduction to Data Science course, focused on analyzing lap timing and telemetry data from the 2026 Formula 1 Singapore Grand Prix using the FastF1 API and official FIA technical documentation.

### Project Goals

- **Goal 1: Impact of Mercedes upgrades.** Analyze the telemetry of Mercedes drivers using different aerodynamic/spec upgrades during the Singapore GP to quantify how car performance differs between specifications.
- **Goal 2: Mercedes Engine Performance across teams.** Four out of eleven teams use Mercedes power units. By isolating engine performance, we evaluate which telemetry details create performance gaps between these teams.
- **Goal 3: Red Bull drivers driving style.** Compare telemetry between Red Bull drivers to analyze how individual driving styles affect lap times on a street circuit.

---

## Repository Structure

```text
├── course_notebooks/
│   ├── HW7/IDS2026_HW07/           # Project setup, business & data understanding
│   └── HW10/IDS2026_HW10/          # Data preparation, modeling, evaluation & poster prep
├── project_notebooks/
│   └── testing_notebook.ipynb      # Initial API exploration and data testing
├── results/                        # The actual results of the project that i found out.
│   ├── Goal_1_Mercedes_upgrades.ipynb
│   ├── Goal_2_Mercedes_Engine difference.ipynb
│   └── Goal_3_RedBull_Teammate_difference.ipynb
├── docs/
│   ├── Outside variables/          # FIA car presentation submissions, PU element logs & notes
│   ├── Qualifying Documents/       # Official FIA qualifying classification & infringement docs
│   └── img/                        # Circuit maps and visual assets
├── requirements.txt                # Python dependencies
├── .gitignore                      # Standard Git ignore configuration
└── README.md                       # Project documentation and guide
```

---

## How to recreate this project?

### Setup & Data Access
* Install dependencies from `requirements.txt`
* Because 2026 FastF1 telemetry requires authentication, add your own F1 TV credentials (`F1_USERNAME` and `F1_PASSWORD`) to a `.env` file in the root folder before running the notebooks in `/results/`.

### Analytical Approach
1. **Set clear goals:** Pick a specific question or topic you want to investigate in Formula 1.
2. **Collect context, not just API numbers:** Relying solely on raw API data is lazy. Gather official FIA technical documents and race weekend news to understand *why* something is happening on track.
3. **Solve the problem with data:** Identify which specific telemetry metrics best isolate the variables you care about to prove or disprove your hypothesis.
4. **Present your findings:** Visualize the results clearly and turn the data into a valuable learning moment.
