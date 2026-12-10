# Lab 2: NVIDIA Nemotron Lightning API Integration

## Project Title
**LearnMate – Academic Study Assistant using NVIDIA Nemotron Lightning**

## 1. Objective
The objective of this laboratory experiment is to develop an AI-powered academic study assistant using Python and the NVIDIA API. The application uses a Large Language Model (LLM) to answer academic questions, explain technical concepts and support students in their learning activities.

## 2. Technologies Used
- Python 3
- NVIDIA API
- NVIDIA Nemotron 3.5 Lightning 30B A3B
- OpenAI Python SDK
- Jupyter Notebook
- python-dotenv
- Visual Studio Code
- Git and GitHub

## 3. Project Description
LearnMate is an AI-based academic assistant designed to help university students with their studies.

It uses NVIDIA Nemotron Lightning through the NVIDIA API to generate responses to user queries.

The assistant provides:
- Simple explanations of academic concepts.
- Examination-oriented notes.
- Practice questions and MCQs.
- Study plans and timetables.
- Step-by-step explanations of technical topics.

## 4. Implementation

The project was implemented using Python in a Jupyter Notebook within Visual Studio Code.

### Step 1: Library Installation
The required Python libraries were installed:
- openai
- python-dotenv
- jupyter
- ipykernel

### Step 2: API Configuration
An NVIDIA API key was generated and stored securely in a `.env` file.

The python-dotenv library was used to load the API key without hardcoding credentials in the notebook.

### Step 3: Model Configuration
The NVIDIA Nemotron Lightning model was configured using the OpenAI-compatible API interface.

**Model ID:** `nvidia/nemotron-3.5-lightning-30b-a3b`

**API Endpoint:** `https://integrate.api.nvidia.com/v1`

### Step 4: Response Generation
A response-generation function was implemented to send messages to the model and retrieve generated answers.

### Step 5: Single-Turn Conversation
The assistant was tested with individual user queries and generated responses.

### Step 6: Multi-Turn Conversation
Conversation history was maintained using a Python list containing system, user and assistant messages.

This allowed the assistant to refer to earlier messages during the same conversation session.

### Step 7: Exception Handling
Basic exception handling was incorporated to manage API-related errors and prevent unexpected application termination.

### Step 8: Testing
The assistant was tested using different academic queries related to Artificial Intelligence, Machine Learning, Python programming and study planning.

## 5. Project Structure

```text
Lab_2_NVIDIA_API/
│
├── Screenshots/
│
├── LearnMate.ipynb
├── README.md
├── Observations.md
├── requirements.txt
├── .env
├── .env.example
└── .gitignore
```

**Note:** The `.env` file contains the private API key and must not be uploaded to GitHub.

## 6. Execution Procedure

1. Clone or download the GitHub repository.
2. Open the project in Visual Studio Code.
3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

4. Create a `.env` file inside the `Lab_2_NVIDIA_API` directory.
5. Add the NVIDIA API key:

```env
NVIDIA_API_KEY=your_nvidia_api_key
```

6. Open `LearnMate.ipynb`.
7. Select the appropriate Python kernel.
8. Execute the notebook cells in sequence.
9. Enter academic queries and observe the generated responses.

## 7. Results

The implementation successfully connected Python with the NVIDIA Nemotron Lightning API.

The notebook executed all nine cells successfully and generated responses for the tested academic queries.

Single-turn and multi-turn conversations were implemented, with conversation history maintained during the session.

## 8. Learning Outcomes

Through this experiment, I learned:

- How to integrate an external LLM API with Python.
- How to configure API credentials securely using environment variables.
- How to use the OpenAI-compatible SDK with NVIDIA endpoints.
- How to implement single-turn and multi-turn conversations.
- How conversational history provides contextual responses.
- How to implement basic exception handling.
- How to test and document an AI-powered application.

## 9. Conclusion

This experiment provided practical experience in integrating Large Language Models with Python applications using the NVIDIA API.

The LearnMate assistant demonstrates how an LLM can be used to develop an academic support application capable of answering student queries and maintaining conversational context.

The project strengthened my understanding of API integration, prompt engineering, conversational AI and secure credential management.

## 10. References

- NVIDIA API Catalog: https://build.nvidia.com/
- NVIDIA Nemotron Lightning API Reference: https://build.nvidia.com/nvidia/nemotron-3.5-lightning-30b-a3b/apireference
- OpenAI Python SDK: https://github.com/openai/openai-python