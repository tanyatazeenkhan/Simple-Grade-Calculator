# Grade Calculator

A lightweight, browser-based tool for calculating weighted course grades and determining the score required on a final exam to reach a target grade.

Built with vanilla HTML, CSS and JavaScript. No dependencies, build step or server required.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [Examples](#examples)
- [Input Validation](#input-validation)
- [Project Structure](#project-structure)
- [Known Limitations](#known-limitations)
- [Roadmap](#roadmap)
- [License](#license)
- [Author](#author)

## Overview

Students typically have several assignments and exams, each contributing a different percentage to the final grade. This application automates the weighted-average calculation and answers a common planning question: *"What score do I need on my final exam to achieve the grade I want?"*

## Features

- **Weighted grade calculation** across any number of assignments and exams
- **Flexible grade input:** numeric scores (0-100) and letter grades (A+ to F)
- **Final exam planner:** computes the exact score required to reach a desired grade
- **Clear outcomes:** required percentage, "Already achieved", or "Impossible" when more than 100% would be needed
- **Input validation** with descriptive error messages
- **Dynamic table:** add more rows on demand
- **Keyboard support:** press Enter to calculate
- **Responsive layout** suitable for desktop and mobile browsers

## Getting Started

### Prerequisites

A modern web browser (Chrome, Edge, Firefox or Safari). No other software is required.

### Installation

```bash
git clone https://github.com/<your-username>/grade-calculator.git
cd grade-calculator
```

Then open `simple_grade_calculator.html` in your browser.

Alternatively, download the HTML file directly and double-click it to run.

## Usage

1. Enter each assignment name, grade and weight (%) in the table. Use **+ add more rows** for additional entries.
2. To plan for a final exam, fill in the **Final Grade Calculator** section:
   - *Your current grade*
   - *The grade you want*
   - *Your final is worth* (%)
3. Click **Calculate** (or press Enter).
4. Read the **Current weighted grade** and **Final exam score needed** in the result box.
5. Click **Clear** to reset all fields.

## How It Works

### Current weighted grade

```
Weighted grade = sum(grade x weight) / sum(weight)
```

Only rows that contain both a grade and a weight are included.

### Score needed on the final exam

```
Needed = (Desired - Current x (100 - FinalWeight) / 100) / (FinalWeight / 100)
```

| Condition | Result displayed |
|-----------|------------------|
| Needed <= 0 | 0% (Already achieved) |
| 0 < Needed <= 100 | Required percentage |
| Needed > 100 | Percentage with "Impossible" notice |

### Letter grade scale

| Letter | Value | Letter | Value |
|:------:|:-----:|:------:|:-----:|
| A+ | 97 | C+ | 77 |
| A  | 90 | C  | 73 |
| A- | 87 | C- | 70 |
| B+ | 87 | D+ | 67 |
| B  | 83 | D  | 63 |
| B- | 80 | D- | 60 |
|    |    | F  | 0  |

## Examples

**Weighted grade**

| Assignment | Grade | Weight |
|------------|:-----:|:------:|
| Homework 1 | 90 | 5% |
| Project | B (83) | 20% |
| Midterm exam | 88 | 20% |

Result: (90 x 5 + 83 x 20 + 88 x 20) / 45 = **86.00%**

**Final exam score needed**

| Current grade | Desired grade | Final weight | Result |
|:-------------:|:-------------:|:------------:|--------|
| 88 | 85 | 30% | 78.00% |
| 80 | 90 | 20% | 98.00% |
| 80 | 95 | 10% | 230.00% (Impossible) |
| 95 | 70 | 20% | 0% (Already achieved) |

## Input Validation

| Invalid input | Behavior |
|---------------|----------|
| Unrecognized grade (e.g. `XYZ`) | Error message displayed |
| Weight outside 0-100 | Error message displayed |
| No complete assignment row | Prompt to enter at least one |
| Final weight of 0 or above 100 | Error message displayed |

## Project Structure

```
grade-calculator/
|-- simple_grade_calculator.html   # Complete application (HTML, CSS, JavaScript)
`-- README.md                      # Project documentation
```

## Known Limitations

- The *Final Grade Goal* and *Weight of Remaining Tasks* fields are not yet connected to the calculation.
- The *Settings* link is a placeholder.
- The "current grade" for the final exam calculation is entered manually rather than taken from the weighted result.
- A- and B+ share the same numeric value (87).
- Data is not persisted between sessions.

## Roadmap

- [ ] Connect the Final Grade Planning section
- [ ] Auto-fill current grade from the calculated weighted grade
- [ ] Customizable letter-grade scale in Settings
- [ ] Local storage and PDF export
- [ ] Delete-row control
- [ ] Dark mode

## License

Distributed under the MIT License. See `LICENSE` for details.

## Author

**Tanya Tazeen Khan**
