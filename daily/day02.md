\# Day 2 – Connecting StudyBuddy to an LLM



\## What I learned

\- An LLM (Large Language Model) generates answers from user prompts.

\- LangChain helps connect Python applications to language models.

\- An API allows my Python application to communicate with an AI model.

\- A system message controls the behaviour and style of the AI assistant.

\- Temperature affects how predictable or varied the AI's responses can be.



\## Tools and Libraries

\- Python

\- LangChain

\- OpenRouter

\- langchain-openai

\- python-dotenv



\## Experiment

I asked the same question: "Explain Java loops in 3 simple sentences."



I tested three system messages:

1\. Patient teacher – simple English.

2\. Strict examiner – important exam points.

3\. Friendly person – cricket examples.



I also tested temperature values 0.3, 0 and 1. The responses varied between runs, and some responses were blank.



\## Provider experience

\- Groq signup was blocked.

\- Gemini free-tier access was unavailable for my project.

\- I used OpenRouter as an alternative and successfully received AI responses.



\## Project files created

\- studybuddy/llm.py

\- .env.example

\- .gitignore

\- requirements.txt



\## Learning outcome

I learned how to connect an AI model to Python using LangChain, use system messages to change the assistant's behaviour, and experiment with temperature settings.

