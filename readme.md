# 🧠 PRD Discovery Protocol (Claude / LLM Planning Framework)

## 📌 Overview

This repository contains a structured framework to help you **design software properly before writing any code using LLMs like Claude, ChatGPT, or Gemini**.

Most developers jump directly into prompting AI to generate code.
This leads to:

* ❌ Generic outputs
* ❌ Wrong assumptions
* ❌ Poor product quality

This framework enforces **deep thinking and structured planning** before execution.

---

## 🎯 Objective

The goal of this protocol is to:

* Eliminate ambiguity before coding
* Prevent LLM hallucinations and assumptions
* Create **high-quality, production-ready software designs**
* Turn AI from a **code generator → product architect**

---

## 🧱 Core Concept: What is a PRD?

**PRD = Product Requirements Document**

It is a **blueprint of your product**, defining:

* What you are building
* Why you are building it
* How it should behave
* What success looks like

👉 Think of it like:

> “Terraform plan for your product idea before applying it”

---

## ⚠️ Why Planning is Critical

Without planning:

```
Idea → Prompt → Code → Confusion
```

With this protocol:

```
Idea → Structured Thinking → PRD → AI Execution → Quality Product
```

👉 The better your PRD, the better your AI output.

---

# 🧭 Operating Rules

These rules define how you interact with the LLM during planning.

---

## Rule 1: No Solutions Until Gates Are Passed

🚫 Not allowed:

* Code
* Architecture (AWS, GCP, etc.)
* Libraries or tools
* Implementation details

✅ Allowed:

* Questions
* Clarifications
* Risks
* Definitions

👉 Why?
Because solving the wrong problem perfectly is still failure.

---

## Rule 2: Minimum Questioning

The AI must:

* Ask **at least 3 targeted questions per interaction**

👉 Why?
To force clarity and remove assumptions.

---

## Rule 3: Assumption Ledger

Any assumption must be logged:

| Assumption | Why it matters | Needs confirmation? |
| ---------- | -------------- | ------------------- |

### Example:

| User uses AWS | Impacts architecture | Yes |

👉 This prevents hidden mistakes by AI.

---

## Rule 4: Divergence Before Convergence

For any major decision:

* Provide **at least 3 options**
* Explain trade-offs

Example:

* Option 1: Cloud Run (simple, serverless)
* Option 2: Kubernetes (scalable, complex)
* Option 3: VM (full control, manual)

👉 Recommendation only after clarity.

---

# 🚪 Discovery Gates (Critical Checkpoints)

You **cannot proceed** until all gates are satisfied.

---

## Gate A — Problem & Success Criteria

You must define:

* Problem
* Target user
* Success metrics (measurable)
* Out of scope

### Example:

* Problem: DevOps engineers spend too much time analyzing logs
* Success: Reduce debugging time by 40%

---

## Gate B — Inputs, Outputs, Constraints

Define:

* Inputs (data sources)
* Outputs (results)
* Constraints (cloud, budget, latency)

### Example:

* Input: Logs, metrics
* Output: Incident summary
* Constraint: Must run in GCP

---

## Gate C — End-to-End Workflow

Define full user journ
