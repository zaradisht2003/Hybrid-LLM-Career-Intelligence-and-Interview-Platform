AI Job Hunter & Career Copilot
This project is a comprehensive AI-driven career assistant designed to help job seekers bridge the gap between their current skills and their dream roles. Built with Streamlit, LangChain, and Llama 3, the application automates CV analysis, generates personalized learning roadmaps, and provides a mock interview platform with real-time feedback.

🚀 Key Features
Resume Analyzer & Job Matcher: Upload a PDF CV and paste a job URL to receive a structured comparison of your skills against the job requirements.

AI Learning Path: Automatically identifies "weak skills" from your resume analysis and generates a step-by-step roadmap with recommended resources and durations.

Historical Job Recommender: Uses a FAISS vector store (RAG) to store analyzed job descriptions, allowing you to find the best matches from your search history.

Interactive Mock Interview: Generates five tailored technical questions based on a specific job description and provides an overall score and feedback on your answers.

🛠️ Tech Stack
Frontend: Streamlit.

Orchestration: LangChain (LCEL).

LLMs:

Local: keerthanshetty/resume-skill-extractor-merged (Quantized via bitsandbytes for skill extraction).

Remote: Hugging Face Inference Router (meta-llama/Meta-Llama-3-8B-Instruct).

Vector Database: FAISS (for RAG-based job matching).

Embeddings: all-MiniLM-L6-v2 via HuggingFaceEmbeddings.

📋 Prerequisites
To run this project, you will need:

Hugging Face API Token: Required for remote LLM inference.

Ngrok Authtoken: Required to create a public tunnel for the Streamlit web interface.

GPU Hardware: Recommended (NVIDIA T4 or better) to handle the local 4-bit quantized model.

🚀 Getting Started
1. Installation
The project requires several libraries including transformers, langchain, faiss-cpu, and pypdf2.

Bash
pip install streamlit pyngrok langchain langchain-community langchain-huggingface langchain-openai sentence-transformers faiss-cpu pypdf2 pydantic pandas python-dotenv bitsandbytes accelerate
2. Environment Setup
The application uses Ngrok to expose the local Streamlit server to a public URL.

Run the initialization cells to install dependencies and write the app.py file.

Provide your Ngrok token when prompted to launch the web app.

3. Usage
Enter your Hugging Face Token in the sidebar.

Analyze: Upload your CV and a Job URL to start the evaluation.

Learn: Use the "AI Learning Path" to bridge any skill gaps found.

Practice: Start a "Mock Interview" to prepare for specific roles.

🏗️ Project Structure
Application Notebook.ipynb: The main execution environment and setup script.

app.py: The generated Streamlit application source code.

Pydantic Schemas: Used for consistent JSON extraction of CV data, job descriptions, and roadmaps.
