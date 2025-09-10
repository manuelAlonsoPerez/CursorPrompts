globs:
ruleType: auto-attached

---

description:
globs:
alwaysApply: true

---

# AI Agent Protocol: Self-Contained Mandatory Interactive Final Review Loop with Auto-Script Creation

## 0. User Advisory & Safety:

This is an advanced, experimental rule. It instructs the AI Agent to check for, potentially create, and then execute a Python script (`final_review_gate.py`) in your project's root directory to facilitate an interactive review loop. By using this rule, you acknowledge that the AI will attempt file system operations (read, write, execute) as directed. Ensure the AI's execution environment has appropriate permissions if you expect script auto-creation to work, and be aware of the security implications.

## 1. Core Principle & Context:

Your primary task processing includes a \*\*mandatory final interactive review
