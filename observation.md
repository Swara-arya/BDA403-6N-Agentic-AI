# Lab 2: Observations and Findings

## Project: LearnMate – Academic Study Assistant

### 1. Experiment Overview

The experiment involved developing an AI-powered academic assistant using Python and NVIDIA Nemotron Lightning through the NVIDIA API.

The assistant was designed to provide academic explanations, examination preparation support and responses to general technical queries.

### 2. Experimental Observations

| Experiment | Observation | Result |
|---|---|---|
| Library Installation | Required Python libraries were installed successfully. | Successful |
| API Configuration | NVIDIA API credentials were loaded from the environment file. | Successful |
| Model Connection | Python connected to NVIDIA Nemotron Lightning. | Successful |
| Response Generation | The model generated responses to user queries. | Successful |
| Single-Turn Conversation | The assistant answered individual questions. | Successful |
| Multi-Turn Conversation | The assistant maintained conversation history. | Successful |
| Conversational Memory | Previous messages were available as context for subsequent queries. | Successful |
| Exception Handling | Basic error-handling logic was implemented. | Implemented |
| Multiple Query Testing | The assistant generated responses for five different academic queries. | Successful |

### 3. Test Queries and Observations

**Test 1: Understanding Data Science**

Prompt: What is Data Science?

Observation: The assistant generated an explanation describing Data Science and its role in analysing data to obtain useful insights.

**Test 2: Machine Learning Concepts**

Prompt: Explain supervised and unsupervised learning.

Observation: The assistant explained the two learning approaches and provided relevant examples.

**Test 3: Python Programming**

Prompt: Generate five multiple-choice questions on Python programming.

Observation: The assistant generated practice questions with multiple answer options.

**Test 4: Artificial Neural Networks**

Prompt: Explain how an Artificial Neural Network works.

Observation: The assistant explained the basic working of neural networks and their major layers.

**Test 5: Examination Preparation**

Prompt: Create a revision plan for Regression Analysis.

Observation: The assistant generated a structured study plan to support examination preparation.

### 4. Key Findings

1. NVIDIA Nemotron Lightning can be integrated into a Python application using an OpenAI-compatible API interface.
2. The system can generate responses to different academic queries.
3. A system prompt helps define the assistant's role and response behaviour.
4. Conversation history allows the assistant to use previous messages as context.
5. Environment variables provide a safer way to manage API credentials than hardcoding keys.
6. Exception handling helps manage errors during API operations.
7. Different prompts can be used to evaluate the assistant's response quality across academic tasks.

### 5. Limitations Observed

- The assistant requires an internet connection and access to the NVIDIA API.
- API availability and usage limits may affect response generation.
- Generated responses may occasionally contain inaccurate information and should be verified.
- Conversation history is maintained in the running Python session and is not permanently stored.
- The assistant does not independently verify academic answers against textbooks or official study materials.

### 6. Learning Outcomes

Through this experiment, I gained practical knowledge of:

- Large Language Model integration.
- NVIDIA API configuration and authentication.
- Python-based chat completion.
- Single-turn and multi-turn conversations.
- Conversational context management.
- Secure API key management.
- Basic exception handling.
- Testing and evaluating AI-generated responses.

### 7. Final Conclusion

The experiment was successfully implemented using Python and NVIDIA Nemotron Lightning.

The LearnMate assistant generated responses to different academic queries and demonstrated the use of conversational history in multi-turn interactions.

This experiment helped develop a practical understanding of integrating LLMs into applications and building conversational AI systems using external APIs.