# EduTutor-MultiAgent-Tutor
EduGuide Multi-Agent Tutor
AI Learning Assistant for Government School Students

Track: Agents for Good – Kaggle x Google 5-Day Agents Intensive Capstone

Overview

EduGuide is a multi-agent educational support system designed to help government school students learn more effectively. It provides instant doubt solving, chapter-wise notes, automatic quiz generation, and personalized study plans.

The project applies the core concepts from the AI Agents Intensive program, including multi-agent workflows, tool integration, memory, sequential and parallel task execution, observability, context engineering, and structured evaluation.

EduGuide aims to be a free, accessible, low-resource learning assistant that brings high-quality academic support to underserved students.

Problem Statement

Students in many government schools face learning difficulties due to limited access to personalized guidance. Teachers often manage large classrooms, leaving little time for individualized explanations. Students depend mainly on textbooks, which often contain complex language that can be hard to understand without additional support.

There is also a lack of affordable digital learning platforms targeted toward low-income communities. Many existing tools require paid subscriptions or advanced devices, making them inaccessible to the students who need them most.

EduGuide addresses these issues by providing an AI-powered support system capable of simplifying concepts, generating study material, providing practice questions, and adapting to each student’s strengths and weaknesses.

Why Agents?

A single chatbot cannot support the depth and variety of learning tasks required in this project. Tasks such as summarizing full chapters, generating multiple types of quizzes, analyzing student performance, and planning study schedules require more complex reasoning, multi-step processing, and the use of tools.

A multi-agent system enables:

Specialized agents for different tasks

Parallel execution for faster quiz generation

Sequential processing for chapter summarization

Integration with external tools (Google Search, custom MCP tools)

Memory-based personalization

Better reasoning, planning, and task decomposition

Agents provide the right structure, flexibility, and intelligence needed to build a reliable educational support system.

System Architecture

EduGuide consists of five primary agents, custom tools, memory components, and an orchestrator. Together, they form a coordinated multi-agent system for educational assistance.

1. Doubt Solver Agent

Provides explanations for student queries.
Uses Google Search for fact-checking to ensure accuracy.
Applies context compaction for efficient conversation management.

2. Notes Generator Agent

Processes full chapters using sequential and loop-based task execution.
Summarizes each section of the content and stores the results in long-term memory.
Useful for generating notes, key points, and simplified chapter versions.

3. Quiz Generator Agent

Runs three sub-agents in parallel:

MCQ generator

Short-answer generator

True/False generator

Outputs are merged into a complete quiz with diverse question types.

4. Study Path Agent

Uses MemoryBank data to evaluate student performance.
Generates personalized weekly study plans based on weaknesses and progress.
Adjusts difficulty and content automatically.

5. Fact-Check Agent

Supports other agents by verifying information using the Search tool.
Reduces hallucinated outputs and improves answer reliability.

Memory System

EduGuide uses two types of memory:

Session Memory

Keeps conversational context active during a session.
Helps continue multi-step student interactions.

Long-Term Memory (MemoryBank)

Stores learning patterns, quiz scores, weak topics, frequently asked doubts, and language preferences.
Supports personalized learning and study recommendations.

Observability

The system includes detailed logging, step-by-step tracing, and performance metrics.

Logs record agent inputs, outputs, and execution times.

Traces show multi-agent workflow steps for debugging and transparency.

Metrics track student progress, agent accuracy, and tool usage.

This improves reliability, debugging, and evaluation.

Repository Structure
EduGuide-MultiAgent-Tutor/
│
├── agents/
│   ├── doubt_solver_agent.py
│   ├── notes_generator_agent.py
│   ├── quiz_parallel_agent.py
│   ├── study_plan_agent.py
│   ├── fact_check_agent.py
│
├── tools/
│   ├── search_tool.py
│   ├── performance_store.py
│
├── memory/
│   ├── session_service.py
│   ├── memory_bank.py
│
├── app/
│   ├── orchestrator.py
│   ├── run.py
│
├── tests/
│   ├── test_agents.py
│   ├── test_memory.py
│   ├── test_tools.py
│
├── docs/
│   ├── architecture-diagram.png
│   ├── demo-screenshots/
│
├── requirements.txt
├── README.md
└── LICENSE

Installation and Setup
1. Clone the repository
git clone https://github.com/your-username/EduGuide-MultiAgent-Tutor.git
cd EduGuide-MultiAgent-Tutor

2. Create a virtual environment
python -m venv venv
source venv/bin/activate

3. Install dependencies
pip install -r requirements.txt

4. Configure environment variables
export GOOGLE_API_KEY="YOUR_KEY"
export GEMINI_PROJECT_ID="YOUR_PROJECT"


Note: Never commit API keys to the repository.

Usage

Run the main orchestrator:

python app/run.py

Examples of supported tasks:

“Explain photosynthesis in simple words.”

“Generate notes for the chapter Motion in a Straight Line.”

“Create a quiz on Nutrition in Plants.”

“Use my previous score to make a study plan.”

“I got 6 out of 10 in Biology. What should I study next?”

Testing

Run all unit tests:

pytest tests/

Demo

Demo screenshots should be placed under:

/docs/demo-screenshots/


If you have a demo video (such as the Kaggle-required YouTube video), include the link here.

Technologies Used

Gemini Flash and Gemini Pro

ADK Python

Google Search Tool

MCP Custom Tools

MemoryBank

Python 3.10+

FastAPI (optional for deployment)

Google Cloud Run or Vertex AI Agent Engine

Deployment

EduGuide supports cloud deployment but does not require it for evaluation.

Option 1: Deploy to Cloud Run
gcloud run deploy eduguide --source . --region asia-south1 --allow-unauthenticated

Option 2: Deploy to Vertex AI Agent Engine

Agents can be uploaded individually, with A2A protocol connecting them.

Deployment configuration files can be placed under:

/deployment/
    cloud-run.yaml
    agent-engine-config.json

Future Improvements

With more development time, the following features could be added:

Voice-based learning assistant

Multi-language support for Indian regional languages

Integration with NCERT textbook datasets

Teacher dashboard for student monitoring

Gamification and reward systems

Offline mode using lightweight on-device models

Image-based doubt solving



Acknowledgments

This project was created as part of the Google × Kaggle 5-Day AI Agents Intensive (November 2025).
It focuses on developing accessible AI learning solutions for underserved educational communities.
