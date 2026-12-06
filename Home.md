# BPMN Modelling for the PMBOK Standard

Welcome to the documentation wiki for this repository! This project provides structured **BPMN (Business Process Model and Notation)** models based on the methodologies introduced by Tomasz Krużel and Jan Werewka in their paper: *"Application of BPMN for the PMBOK Standard Modelling to Scale Project Management Efforts in IT Enterprises"*.

---

## 📌 Project Overview

Managing IT projects of varying sizes requires adaptable frameworks. While the **PMBOK (Project Management Body of Knowledge)** defines comprehensive project management processes, applying all of them rigidly can overwhelm small-to-medium projects. 

This repository bridges that gap by offering executable and visual BPMN diagrams that allow IT enterprises to **scale project management efforts** dynamically based on project size, risk, and complexity.

### Key Objectives
* **Standardization:** Translate standard PMBOK processes into universally understood BPMN 2.0 workflows.
* **Scalability:** Provide tailoring rules to activate, bypass, or merge processes depending on project scale (Small, Medium, Enterprise).
* **Artifact Traceability:** Explicitly map inputs, tools/techniques, and outputs (ITTOs) as BPMN data objects.

---

## 🗂️ Architecture & Modelling Approach

Following the methodology of Krużel & Werewka, the models in this repository are organized into a three-tier hierarchy:

| Tier | Model Type | Description |
| :--- | :--- | :--- |
| **Level 1** | **Global Process Map** | High-level interaction across the 5 PMBOK Process Groups (Initiating, Planning, Executing, Monitoring & Controlling, Closing). |
| **Level 2** | **Sub-Process Flows** | Detailed BPMN diagrams breaking down individual Knowledge Areas and their 42 core processes. |
| **Level 3** | **Artifact & Data Flows** | Granular mapping of project documents, deliverables, and data objects passing between tasks. |

---

## ⚙️ Scaling Guidelines

To adapt the PMBOK framework to your IT enterprise's needs, use the repository's scaling tiers:

* **Tier 1: Lightweight (Small Projects / Agile Teams)**
  * Focuses on core initiating, iterative execution, and basic closure.
  * Merges planning artifacts (e.g., combining Scope, Schedule, and Cost baselines into a single lightweight charter).
* **Tier 2: Standard (Medium Projects)**
  * Implements standard risk, quality, and stakeholder management sub-processes.
  * Introduces formal change control gateways.
* **Tier 3: Comprehensive (Large / Enterprise Projects)**
  * Full implementation of all PMBOK processes, strict governance gates, and formal procurement/communications workflows.

---

## 💡 Practical Applications
* **Workflow Automation:** Compatible with engines like Camunda, Elsa, or Flowable by enabling executable flags and event-driven gateways [https://github.com/HansFromOuterSpace/PMBOK-BPMN-model](https://github.com/HansFromOuterSpace/PMBOK-BPMN-model).
* **Interactive Portals & Training:** Embeddable via `bpmn-js` for training and process visualization [https://github.com/HansFromOuterSpace/PMBOK-BPMN-model](https://github.com/HansFromOuterSpace/PMBOK-BPMN-model).
* **Software Architecture & Knowledge Graphs:** Parse XML for state machines, or transform into RDF/OWL ontologies for SPARQL querying [https://github.com/HansFromOuterSpace/PMBOK-BPMN-model](https://github.com/HansFromOuterSpace/PMBOK-BPMN-model).
* **Simulation & Auditing:** Use BPSim or Camunda Optimize for bottleneck analysis and methodology tailoring [https://github.com/HansFromOuterSpace/PMBOK-BPMN-model](https://github.com/HansFromOuterSpace/PMBOK-BPMN-model).

## 🚀 Getting Started

### Prerequisites
To view, edit, or execute the `.bpmn` files in this repository, you can use any BPMN 2.0 compliant tool:
* [Camunda Modeler](https://camunda.com) (Desktop / Open Source)
* [bpmn.io](https://bpmn.io) (Web-based viewer/editor)
* [Bizagi Modeler](https://bizagi.com)

### Usage
1. Clone the repository:
   ```bash
   git clone https://github.com/HansFromOuterSpace/PMBOK-BPMN-model
   ```
2. Navigate to the `/models` directory and select the scaling tier matching your project profile.
3. Open the desired `.bpmn` file in your preferred modeler to customize gateways, lanes (roles), and data objects.

---

## 📚 Academic Reference

This repository is inspired by and structured around the following research:
> **Krużel, T., & Werewka, J. (2011).** *Application of BPMN for the PMBOK Standard Modelling to Scale Project Management Efforts in IT Enterprises.* 

---

## 🤝 Contributing

Contributions are welcome! If you have created additional PMBOK sub-process diagrams, updated models to align with newer PMBOK editions (e.g., PMBOK 6th or 7th Edition), or built automation scripts for Camunda/Flowable, please submit a Pull Request.
