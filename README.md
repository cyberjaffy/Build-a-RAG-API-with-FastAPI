<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a RAG API with FastAPI

**Project Link:** [View Project](http://learn.nextwork.org/projects/ai-devops-api)

**Author:** Abubakar Jafaru  
**Email:** abubakarjafaru9090@gmail.com

---

![Image](http://learn.nextwork.org/elated_navy_proud_coriander/uploads/ai-devops-api_g3h4i5j6)

---

## Introducing Today's Project!

In this project, I will demonstrate mu skills in using a modern web framework like FAST api to build a Retrieval Augumented Generation (RAG) I'm doing this project to learn how to build my very own AI model using python, chromadb ollama and Fast api to build a RAG API

### Key services and concepts

Services I used were Python, Ollama, FastAPI, Chroma and Swagger UI. Key concepts I learnt include setting up local AI development, building a RAG API, creating interactive API documentation, testing APIs, and understanding production-ready APIs with automatic documentation

### Challenges and wins

This project took me approximately 3 hours because of the fluctuation in my internet's speed. The most challenging part was actually setting up the Python environment and installing the dependencies because it took a lot of time and multiple tries to get them all installed and configured correctly. It was most rewarding to actually finish up and run the RAG API and see it work locally without the need for internet connection or external APIs.

### Why I did this project

I did this project because of my interest in AI as a DevOps engineer, specifically how to develop and tailor AI models for specific projects and utilize particular contexts. This project allowed me to explore building an AI-powered API that leverages my own knowledge base, which aligns with my goal of understanding how to integrate AI into practical applications.

---

## Setting Up Python and Ollama

In this step, I'm setting up Python and Ollama. Python is the programing language used to build the RAGAPI,  Ollama is the Large Language Model (LLM) which i am directly installing on my pc to connect my fast api to AI models. 

### Python and Ollama setup

![Image](http://learn.nextwork.org/elated_navy_proud_coriander/uploads/ai-devops-api_i9j0k1l2)

### Verifying Python is working

### Ollama and tinyllama ready

As mentioned earlier Ollama is an LLM which enables connecting and utilizing AI models.  One of those models is tinyllama, which is a lightweight and compact open source LLM with over 1 billion parameters designed to run on devices with limited resources. Ollama works by passing the information requested by the RAGAPI through chromadb and which searches its context and retrieves a context based on the querried question. it wil now pass the information to ollama which uses tinyllama model to generate a human like resoponse. The generation part of my RAGAPI is powered by Ollama using tinyllama as its model.

---

## Setting Up a Python Workspace

In this step, I'm setting up the workspace to write and run my python code. i need to create and activate a virtual environment to ensure that my project's dependencies are isolated from other Python projects on my machine. This prevents conflicts and keeps my project clean and manageable. 

### Python workspace setup

### Virtual environment

A virtual environment is a self-contained directory that holds a specific Python installation and its associated packages, isolated from other Python projects on your system. I created one for this project to manage the specific dependencies required for the RAG API, ensuring that the correct versions of FastAPI, Uvicorn, ChromaDB, and Ollama are used without conflicting with other projects. Once I activate it, my terminal prompt shows (venv) at the beginning, indicating that I am working within this isolated environment. To create a virtual environment, I used the command python3.13 -m venv venv (for macOS) or py -3.13 -m venv venv (for Windows).

### Dependencies

The packages I installed are FASTAPI, Chromadb, Uvicorn and Ollama. FastAPI is used for s used for creating my API and handling web requests. It's what makes your application accessible via HTTP requests. Chroma is used for storing your document embeddings and searching through them. When someone asks a question, Chroma finds the most relevant information in that context. Uvicorn is used foris used for running my FastAPI app. It is the server that actually starts my API and listens for requests.  Ollama is used for is used for letting your API talk to the Ollama service on your computer. This is how your API sends questions to the AI model and gets answers back.

![Image](http://learn.nextwork.org/elated_navy_proud_coriander/uploads/ai-devops-api_u1v2w3x4)

---

## Setting Up a Knowledge Base

In this step, I'm creating a knowledge base for ChromaDB to reference when prompted a query. It checks the context and if it matches, it retrieves the data. A knowledge base is a collection of your own documents that provides accurate, up-to-date information about specific topics to AI models. I need it because AI models like tinyllama have limited knowledge from their training data, and by providing a knowledge base, I can give the AI relevant information to generate accurate answers.

### Knowledge base setup

![Image](http://learn.nextwork.org/elated_navy_proud_coriander/uploads/ai-devops-api_t1u2v3w4)

### Embeddings created

Embeddings are numerical representations of text that capture semantic meaning. I created them by running the embed.py script, which processes my documents and stores these embeddings in a vector database. The db/ folder contains this Chroma embeddings database. This is important for RAG because it allows the system to efficiently search my knowledge base for relevant information, which is then used to augment the AI's response, making it more accurate and contextually aware.

---

## Building the RAG API

In this step, I'm building a RAG API. An API is an Application Programming Interface that lets software retrieve and share data with other apps. FastAPI is a modern Python web framework for building APIs that is designed to be fast, easy to use, and automatically generates interactive documentation. I'm creating this because making my RAG system an API means others can use it beyond my terminal, allowing for integration into web UIs, mobile apps, other services, or sharing with teammates.

### FastAPI setup

### How the RAG API works

My RAG API works by first receiving a question at its /query endpoint. Then, ChromaDB searches through my knowledge base to find the most relevant information, which is called "context." This context is then combined with the original question and sent to Ollama, which uses the tinyllama model to generate a human-like answer. Finally, the API returns this AI-generated answer.Its main components are:

FastAPI: Creates your API and handles web requests.

ChromaDB: Stores your document embeddings and searches through them for relevant information.

Ollama: Acts as a bridge, allowing your API to communicate with and utilize AI models like tinyllama to generate responses.
Uvicorn: Runs your FastAPI app, serving it and listening for incoming requests.

![Image](http://learn.nextwork.org/elated_navy_proud_coriander/uploads/ai-devops-api_f3g4h5i6)

---

## Testing the RAG API

In this step, I'm testing my RAG API. I'll test it using curl or PowerShell to send a query, and by exploring my API with Swagger UI. Swagger UI is the interactive documentation automatically generated by FastAPI. I'll use it to test the /query endpoint with a question like "What is Kubernetes?"

### Testing the API

### API query breakdown

In this step, I'm testing my RAG API. I queried my API by running the command curl -X POST "http://127.0.0.1:8000/query" -G --data-urlencode "q=What is Kubernetes?". The command uses the POST method, which means we are sending data (a question) to the server. The API responded with a JSON object containing the answer, such as {"answer":"Kubernetes is a container orchestration platform that helps manage containers at scale..."}.

![Image](http://learn.nextwork.org/elated_navy_proud_coriander/uploads/ai-devops-api_g3h4i5j6)

### Swagger UI exploration

Swagger UI is interactive API documentation automatically generated by FastAPI. I used it to test the /query endpoint by visiting http://127.0.0.1:8000/docs in my browser, expanding the /query endpoint, clicking "Try it out", entering a question in the q parameter field, and clicking "Execute". The best part about using Swagger UI was it provided a much more visual and interactive way to test my API compared to using curl.

---

## Adding Dynamic Content

In this project extension, I'm adding a new /add endpoint to my RAG API. This endpoint will allow me to dynamically add content to my knowledge base through the API, making my system more flexible and production-ready.

### Adding the /add endpoint

![Image](http://learn.nextwork.org/elated_navy_proud_coriander/uploads/ai-devops-api_w9x0y1z2)

### Dynamic content endpoint working

The /add endpoint allows me to dynamically add content to my knowledge base through the API. This is useful because it means I no longer have to manually edit files or re-run scripts to update my knowledge base. Instead, other applications can expand my knowledge base in real-time, making my RAG system more flexible and production-ready.

---

---
