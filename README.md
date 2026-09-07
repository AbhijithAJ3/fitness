# Helix AI — Personalized Health & Fitness Planner

Helix AI is a Streamlit-based AI application that generates personalized workout and diet plans based on a user's physical profile, fitness goals, and training preferences.

## Features

- Collects user profile and training preferences through a Streamlit interface
- Uses a CrewAI multi-agent workflow
- Includes specialized AI agents for:
  - Health intake
  - Workout planning
  - Diet planning
  - Plan review
- Uses Gemini 2.5 Flash as the LLM
- Implements Retrieval-Augmented Generation (RAG)
- Uses ChromaDB as a vector database for fitness knowledge
- Retrieves relevant fitness information based on user input
- Uses Tavily Search for additional fitness information
- Displays personalized plans through Streamlit
- Allows users to download the generated plan as a `.txt` file

## Architecture

```text
User
  |
  v
Streamlit UI
  |
  v
Profile + Training Preferences
  |
  v
RAG Retrieval
  |
  v
ChromaDB
  |
  v
Relevant Fitness Knowledge
  |
  v
CrewAI Workflow
  |
  +--> Workout Planner
  |
  +--> Diet Planner
  |
  +--> Reviewer
  |
  v
Final Personalized Plan
