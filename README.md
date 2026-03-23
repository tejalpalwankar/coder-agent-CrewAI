# 💻 AI Coding Agent (CrewAI)
**Multi-Agent System for Automated Code Generation, Execution, and Validation**

---

## 📌 Overview

This project implements an **AI-powered coding agent** that can:

- Understand a programming assignment  
- Plan the solution  
- Generate Python code  
- Execute the code safely  
- Validate the output  

Unlike basic code generation tools, this system includes **execution + feedback**, making it closer to a real developer workflow.

---

## 🧠 Architecture

```mermaid
flowchart TD
    A[User Input: Assignment] --> B[Coder Agent]

    B --> C[Code Planning]
    C --> D[Code Generation]

    D --> E[Safe Execution Environment]
    E --> F[Execution Output]

    F --> G[Final Output File]

    subgraph Execution Layer
        E
    end
````

---

## ⚙️ How It Works

### 🧑‍💻 Coder Agent

The system uses a single specialized agent that performs:

1. **Planning**

   * Breaks down the problem
2. **Code Generation**

   * Writes clean Python code
3. **Execution**

   * Runs the code in a controlled environment
4. **Validation**

   * Ensures output correctness

📄 Defined in: 

---

## 🔄 Task Pipeline

The workflow is sequential:

1. Receive assignment
2. Generate solution
3. Execute code
4. Save output

📄 Task definition: 

---

## 🔐 Safe Code Execution

* Uses **sandboxed execution mode**
* Runs inside a controlled environment (Docker-based safety)
* Prevents unsafe operations

📄 Implementation: 

---

## 🛠️ Tech Stack

* Python
* CrewAI
* OpenAI GPT-4o-mini
* Docker (safe execution environment)
* Pydantic
* YAML configuration

---

## 📂 Project Structure

```bash
coder-agent/
│
├── src/coder/
│   ├── crew.py              # Agent orchestration
│   ├── main.py              # Entry point
│   └── config/
│       ├── agents.yaml      # Agent definition
│       └── tasks.yaml       # Task pipeline
│
├── output/
│   └── code_and_output.txt  # Generated code + output
│
├── README.md
```

---

## ▶️ Setup & Run

### 1. Install dependencies

```bash
pip install uv
crewai install
```

---

### 2. Ensure Docker is installed

This is required for safe execution:

```bash
https://docs.docker.com/desktop/
```

---

### 3. Run the system

```bash
crewai run
```

---

## 📊 Example Use Case

**Input**

```text
Write a python program to compute the first 10,000 terms of a mathematical series
```

**Output**

* Generated Python code
* Execution results
* Saved to `output/code_and_output.txt`

---

## 🧩 Key Features

* End-to-end coding pipeline (plan → code → execute → validate)
* Safe execution environment using Docker
* Automatic output generation
* Modular agent-based design
* Clean separation of logic and configuration

---

## 🔮 Future Improvements

* Multi-language support (C++, Java, etc.)
* Error debugging agent
* Unit test generation
* Code optimization agent
* Web UI for interaction

---

## ⚠️ Note

This project is based on a CrewAI template and has been extended with:

* Code execution capability
* Validation pipeline
* Production-style agent workflow

---

## ⭐ Summary

This project demonstrates:

* AI-driven code generation systems
* Safe execution pipelines
* Agent-based automation
* Structured problem-solving workflows


