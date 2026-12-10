# BDA403-6N – Agentic AI
## Laboratory Experiments – Introduction to AI Agents and Large Language Models

**Course:** B.Sc. Data Science  
**Subject Code:** BDA403-6N  
**Subject:** Agentic AI

---

## Project Overview

This repository contains the practical implementations of two laboratory experiments focused on Artificial Intelligence Agents and Large Language Models (LLMs).

The experiments explore the development of customized AI assistants, prompt engineering, API integration, conversational memory and the practical application of LLMs using Python.

The project consists of two independent laboratory experiments:

1. **Lab 1 – Building a Custom GPT Assistant with a Persona and Instructions**
2. **Lab 2 – OpenAI-Compatible API Integration with Python using NVIDIA Nemotron Lightning**

## Laboratory Experiments

### Lab 1: Custom GPT Assistant – LearnMate

**Objective:**

To create a customized AI assistant with a defined persona, objectives, instructions and response guidelines for an academic application.

**Assistant Name:** LearnMate – Academic Study Assistant

**Description:**

LearnMate is a customized academic assistant designed to support university students in their learning and examination preparation.

**Key Features:**
- Explains academic concepts in simple language.
- Prepares concise examination notes.
- Generates multiple-choice questions.
- Creates personalized study timetables.
- Explains technical concepts with examples.
- Follows defined persona and response instructions.

**Implementation Activities:**
- Defined the assistant's persona and objectives.
- Created customized instructions and constraints.
- Tested the assistant using different prompts.
- Evaluated generated responses.
- Refined instructions to improve response quality.
- Documented observations and learning outcomes.

**Folder:** `Lab_1_Custom_GPT/`

### Lab 2: NVIDIA Nemotron Lightning API Integration

**Objective:**

To develop an AI-powered academic assistant using Python and the NVIDIA API for chat completions.

**Project Name:** LearnMate – Academic Study Assistant

**Model:** NVIDIA Nemotron 3.5 Lightning 30B A3B

**Description:**

This experiment integrates an NVIDIA-hosted Large Language Model into a Python application using the OpenAI-compatible API interface.

**Key Features:**
- NVIDIA API integration.
- Secure API credential management using environment variables.
- Single-turn conversations.
- Multi-turn conversations.
- Conversational history management.
- Basic exception handling.
- Testing with different academic queries.

**Technologies Used:**
- Python
- NVIDIA API
- NVIDIA Nemotron Lightning
- OpenAI Python SDK
- python-dotenv
- Jupyter Notebook
- Visual Studio Code

**Folder:** `Lab_2_NVIDIA_API/`

---

## Repository Structure

```text
BDA403-6N-Agentic-AI/
│
├── Lab_1_Custom_GPT/
│   │
│   ├── Screenshots/
│   ├── GPT_Instructions.md
│   ├── Test_Prompts.md
│   └── Observations.md
│
├── Lab_2_NVIDIA_API/
│   │
│   ├── Screenshots/
│   ├── LearnMate.ipynb
│   ├── README.md
│   ├── Observations.md
│   ├── requirements.txt
│   ├── .env.example
│   └── .gitignore
│
└── README.md
```

**Note:** The actual `.env` file containing the NVIDIA API key is excluded from the repository for security.

---

## Installation and Execution

### Prerequisites

- Python 3.x
- Visual Studio Code
- Jupyter Notebook extension
- Git
- NVIDIA API account and API key

### Step 1: Clone the Repository

```bash
git clone https://github.com/Swara-arya/BDA403-6N-Agentic-AI.git
```

### Step 2: Open the Project

Open the cloned repository in Visual Studio Code.

### Step 3: Install Dependencies

Navigate to the Lab 2 directory:

```bash
cd Lab_2_NVIDIA_API
```

Install the required packages:

```bash
pip install -r requirements.txt
```

### Step 4: Configure API Credentials

Create a `.env` file inside `Lab_2_NVIDIA_API/` and add:

```env
NVIDIA_API_KEY=your_nvidia_api_key
```

Never upload your actual API key to GitHub.

### Step 5: Run the Notebook

1. Open `LearnMate.ipynb` in Visual Studio Code.
2. Select the appropriate Python kernel.
3. Execute the notebook cells sequentially.
4. Test the assistant using different academic queries.

---

## Key Learning Outcomes

Through these laboratory experiments, I gained practical experience in:

- Understanding customized AI assistants and their applications.
- Designing personas, objectives and system instructions.
- Practising prompt engineering.
- Understanding Large Language Models.
- Integrating external LLM APIs with Python.
- Managing API credentials securely.
- Implementing single-turn and multi-turn conversations.
- Maintaining conversational context.
- Handling API-related exceptions.
- Testing, evaluating and documenting AI applications.
- Using Git and GitHub for project management and version control.

## Conclusion

These experiments provided hands-on experience in designing and implementing AI-powered conversational applications.

Lab 1 demonstrated how customized instructions and prompt engineering can shape an AI assistant's behaviour, while Lab 2 demonstrated how an external Large Language Model can be integrated into a Python application using the NVIDIA API.

Together, these experiments strengthened my practical understanding of AI agents, LLM integration, conversational AI and application development.

---

## References

- [NVIDIA API Catalog](https://build.nvidia.com/)
- [NVIDIA Nemotron Documentation](https://build.nvidia.com/nvidia)
- [OpenAI Python SDK](https://github.com/openai/openai-python)
- [Python Documentation](https://docs.python.org/3/)

---

**Repository:** [BDA403-6N-Agentic-AI](https://github.com/Swara-arya/BDA403-6N-Agentic-AI)

**Subject:** BDA403-6N – Agentic AI  
**Programme:** B.Sc. Data Science