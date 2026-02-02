# Hierarchical Agent-Subagent Architecture for Financial Simulation

![Status](https://img.shields.io/badge/Status-Research%20Proposal-blue)
![Focus](https://img.shields.io/badge/Focus-Agent--Based%20Modeling-green)
![Model](https://img.shields.io/badge/Model-LLM%20%2B%20Student--t-orange)

## 1. Introduction & Motivation
Traditional Agent-Based Models (ABMs) often struggle to capture the "irrational" volatility and fat-tail events characteristic of real-world financial markets due to rigid, rule-based logic. Conversely, while Large Language Models (LLMs) can mimic human sentiment, simulating thousands of them is computationally prohibitive.

This project proposes a **Hierarchical Agent-Subagent Architecture** to bridge this gap. By separating high-level sentiment analysis (LLM) from low-level trade execution (Rule-based), we aim to achieve a viable tradeoff between computational efficiency, interpretability, and high-fidelity simulation.

## 2. Proposed Architecture

### 2.1 The Hierarchical Structure
The model distinguishes between two classes of entities:
*   **Agents (The Archetypes):** Driven by small-scale LLMs (e.g., Llama-3-8B). They act as "Fund Managers," observing market health, historical performance, and economic cycles.
*   **Subagents (The Crowd):** Thousands of rule-based units that execute trades based on statistical parameters ($\mu, \sigma$) defined by their parent Agent.

### 2.2 Student-t Distribution & Fat Tails
Instead of a standard Normal distribution, subagent variables (Confidence Level, Risk Tolerance) are generated using a **Student-t distribution**. This ensures the natural emergence of:
*   **Black Swan Events:** Caused by outliers in the "fat tails."
*   **Liquidity Shocks:** Driven by panic sellers or aggressive speculators.

## 3. Evolutionary Initialization (Social Learning)
To solve the initialization problem common in ABMs, we implement a "Social Learning" phase before the actual simulation:
1.  **Elimination:** Bottom 20% of agents are removed based on Sharpe Ratio.
2.  **Reproduction & Inheritance:** New agents are spawned by crossing over parameters from the Top 20% ("Smart Money") and Middle 60% ("Average Market").

## 4. Optimization & Validation
*   **Optimization:** Bayesian Optimization will be used to tune market-wise and agent-wise parameters.
*   **Validation:** The model will be tested against **Tail-GAN** (Zhang et al., HKUST GZ) to verify its ability to simulate extreme market scenarios and stylized facts.

## 5. Roadmap
- [x] Research Proposal & Architecture Design
- [ ] Initial implementation of LLM "Trader Personas" (Bailard, Biehl, and Kaiser Model)
- [ ] Development of the Subagent execution engine
- [ ] Integration of Evolutionary Initialization
- [ ] Backtesting and comparison with Tail-GAN baselines

---
*Author: Alex Guo*
*Date: Feb 2026*