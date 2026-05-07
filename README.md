# CLIPS Expert Architect (v6.1) for Ollama

[![Ollama Hub](https://img.shields.io/badge/Ollama-marcobaturan/clips--expert--7b-blue)](https://ollama.com/marcobaturan/clips-expert-7b)
[![CLIPS Version](https://img.shields.io/badge/CLIPS-6.4.2-green)](https://www.clipsrules.net/)

A highly specialized AI assistant for the **CLIPS (C Language Integrated Production System)** programming language. This model is designed to provide compiler-ready, senior-level snippets, focusing on rule-based paradigms and avoiding procedural contamination from other languages.

## 🚀 Overview

The **CLIPS Expert Architect** is based on the `qwen2.5-coder:7b` architecture, refined through a process of **Strict System Steering** and **Knowledge Base Injection**. It addresses the common "Lisp-relapse" issue found in smaller LLMs, ensuring that code follows the declarative nature of expert systems.

### Key Technical Features:
- **Declarative Enforcement**: Prioritizes `defrule` and the Rete engine over procedural `deffunction` blocks.
- **COOL Expertise**: Full support for CLIPS Object-Oriented Language (Classes, Message-Handlers, and Instance matching).
- **Anti-Lisp Guardrails**: Explicitly trained to avoid `let`, `progn`, `lambda`, and other non-CLIPS keywords.
- **Truth Maintenance**: Native understanding of the `logical` conditional element and Certainty Factors (CF).

---

## 🛠️ Installation & Setup

To run this model locally using Ollama:

1. **Clone this repository**:
   ```bash
   git clone https://github.com/marcobaturan/ollama-clips-expert
   cd ollama-clips-expert
   ```

2. **Pull the base model**:
   ```bash
   ollama pull qwen2.5-coder:7b
   ```

3. **Create the expert model**:
   ```bash
   ollama create clips-expert -f Modelfile-7B-Clips-Final
   ```

4. **Run the assistant**:
   ```bash
   ollama run clips-expert
   ```

---

## 🧪 Master 30-Level Stress Test Battery

This model has passed a rigorous 30-stage Quality Control battery, ranging from basic syntax to complex nuclear plant safety simulations.

### **Phase 1: Fundamental Syntax**
1. **Book Template**: Basic `deftemplate` and `deffacts` design.
2. **Adult Finder**: Simple pattern matching with numeric constraints.
3. **Threshold Check**: Using `defglobal` within rules.
4. **String Logic**: Case-insensitive matching using `str-compare`.
5. **Geometry Helper**: Mathematical `bind` actions in the RHS.
6. **Unique ID**: Identifying and retracting duplicate facts.
7. **Negative Logic**: Using `not` for absence detection.
8. **Constraint Connectives**: Advanced `&` and `|` usage in patterns.
9. **Counter Update**: Safe state modification using `modify`.
10. **Fact Indexing**: Identifying facts by their internal index.

### **Phase 2: Intermediate Logic & Memory**
11. **Header Match**: Basic `multifield` expansion.
12. **List Extraction**: Slicing multifield variables.
13. **Truth Maintenance**: Using the `logical` CE for fact dependencies.
14. **Salience Management**: Priority-based agenda control.
15. **Namespaces**: Multi-module `export/import` logic.
16. **Engine Attention**: Switching module `focus` dynamically.
17. **Existence Check**: Using the `exists` conditional element.
18. **Universal Quantification**: Using `forall` for system-wide checks.
19. **Recursive Facts**: Implementing countdowns without procedural loops.
20. **Dynamic Retraction**: Pattern-based mass retraction.

### **Phase 3: Expert Architect (COOL & Systems)**
21. **Base Class**: Defining `is-a USER` architectures.
22. **Inheritance**: Subclassing and slot inheritance.
23. **Message Handlers**: Pure COOL message passing logic.
24. **Object Pattern**: Using the `object` CE in rules.
25. **Self-Slot Access**: Using `?self:slotname` in handlers.
26. **Certainty Factors**: Implementing MYCIN-style combination logic.
27. **Conflict Resolution**: Logic to select facts based on heuristic weight.
28. **Diagnostic Shell**: Integrating user input into the inference engine.
29. **Reset Logic**: Designing truth-maintenance cascades.
30. **Final Challenge**: Full Nuclear Plant Safety System (Hybrid Rules/Objects).

---

## 📊 Technical Specs & Environment

- **Development Environment**: Debian 12 (Linux).
- **Tested Hardware**: AMD Ryzen 7 4000 (8 Cores), 16GB RAM, Radeon Integrated Graphics.
- **Inference Speed**: ~40-60 tokens/sec (CPU-based).
- **RAM Footprint**: ~4.7GB (VRAM/RAM).

---

## ⚠️ Important QA Notes

While this model is a significant improvement over general-purpose LLMs, users should be aware of:
- **Procedural Bias**: For extremely long iterative tasks, the model may occasionally attempt to use Lisp `progn` blocks. 
- **HTML Entities**: The model is steered to avoid `&gt;`, but always verify literal `>` usage in constraints.
- **COOL Rules**: Remember to use the `object` pattern in the LHS when matching class instances.

---

## 👨‍🔬 Author & Contributors

**Lead Quality Control Engineer**: [marcobaturan](https://github.com/marcobaturan)

Feel free to open an issue or a pull request if you find new edge cases or want to contribute to the knowledge base!
