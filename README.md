# Principles of Artificial Intelligence Lab Record 🤖🧠

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Prolog](https://img.shields.io/badge/Prolog-SWI--Prolog-red.svg)](https://www.swi-prolog.org/)
[![Build Status](https://github.com/Mukilan-s18/POAI-RECORD/actions/workflows/ci.yml/badge.svg)](https://github.com/Mukilan-s18/POAI-RECORD/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📌 Project Overview
This repository contains a comprehensive collection of fundamental Artificial Intelligence algorithms and classical problems, implemented as part of the **Principles of Artificial Intelligence (POAI)** coursework. The implementations bridge theoretical concepts with practical code, focusing on search strategies, logical reasoning, and decision-making systems.

By standardizing these experiments, this repository serves as an educational reference for AI classical algorithms—demonstrating clean structure, logic programming, and object-oriented implementations of complex problem-solving strategies.

## ⚙️ Tech Stack & Concepts
* **Languages:** Python 3.8+, Prolog
* **Core Concepts Covered:**
  * Uninformed & Informed Search Algorithms (DFS, A*)
  * Adversarial Search (Minimax)
  * Knowledge Representation & Reasoning (Forward/Backward Chaining)
  * Logic Programming (Unification, Resolution)
  * Fuzzy Logic Systems

## 🧪 Experiments & Implementations

| #  | Experiment Name | Description | File |
|:---|:---|:---|:---|
| 1  | **8 Queens Problem** | Backtracking approach to place 8 non-attacking queens on a chessboard. | [8 queens.py](./8%20queens.py) |
| 2  | **A\* Search Algorithm** | Informed search strategy using heuristics to find the shortest path. | [A search algorithm.py](./A%20search%20algorithm.py) |
| 3  | **Depth First Search** | Uninformed traversal strategy for trees and graphs. | [Depth First Search.py](./Depth%20First%20Search.py) |
| 4  | **Backward Chaining** | Goal-driven inference engine moving from goals to facts. | [IMPLEMENTATION OF BACKWARD CHAINING](./IMPLEMENTATION%20OF%20BACKWARD%20CHAINING) |
| 5  | **Blocks World Program** | Planning algorithm operating on a set of blocks on a table. | [IMPLEMENTATION OF BLOCKS WORLD PROGRAM](./IMPLEMENTATION%20OF%20BLOCKS%20WORLD%20PROGRAM) |
| 6  | **Fuzzy Inference System** | Implementation of logic that deals with approximate rather than fixed reasoning. | [IMPLEMENTION OF A FUZZY INFERENCE SYSTEM](./IMPLEMENTION%20OF%20A%20FUZZY%20INFERENCE%20SYSTEM) |
| 7  | **Forward Chaining** | Data-driven inference engine moving from facts to conclusions. | [IMPLEMENTION OF FORWARD CHAINING](./IMPLEMENTION%20OF%20FORWARD%20CHAINING) |
| 8  | **Simple Clause Logic** | Basic propositional logic and clause manipulation. | [Implementation of simple Clause](./Implementation%20of%20simple%20Clause) |
| 9  | **Unification & Resolution** | First-order logic algorithms to prove theorems by contradiction. | [Implementation of unification and resolution algorithm](./Implementation%20of%20unification%20and%20resolution%20algorithm) |
| 10 | **Minimax Algorithm (Python)** | Decision rule for minimizing the possible loss for a worst case scenario. | [MINIMAX algorithm.py](./MINIMAX%20algorithm.py) |
| 11 | **Minimax Algorithm (Prolog)** | Logic programming implementation of the Minimax strategy. | [Prolog MINMAX algorithm](./Prolog%20MINMAX%20algorithm) |

## 🚀 CI/CD Integration
This repository leverages **GitHub Actions** for Continuous Integration.
* **Automated Syntax Checking:** Ensures all Python scripts compile cleanly without syntax errors on every push or pull request to the `main` branch.
* **Pipeline Structure:** The CI pipeline is defined in `.github/workflows/ci.yml`.

## 🛠️ Usage
To run the Python implementations:
```bash
# Example: Running the A* Algorithm
python3 "A search algorithm.py"
```

To test Prolog scripts (requires SWI-Prolog):
```bash
swipl -s "Prolog MINMAX algorithm"
```

---
*Built with a focus on Educational Value, Clean Code, and Classical AI methodologies.*
