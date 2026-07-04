# TravelOps AI 🌍✈️

TravelOps AI is an AI-powered travel planning platform that generates complete travel plans using Agentic AI and workflow automation.

## Features
- Destination insights
- Weather analysis
- Budget estimation
- Hotel recommendations
- Flight estimates
- Day-wise itinerary
- Travel tips and packing suggestions
- Professional PDF reports

## Tech Stack
- n8n
- Python
- FastAPI
- Supabase
- Lovable
- OpenAI / Gemini APIs
- PDFShift
- PostgreSQL

## Architecture
User → Lovable Frontend → n8n Webhook → AI Agents → HTML Report → PDF Generation → Supabase Storage → Frontend Response

## Project Structure
backend/ - n8n workflow export
frontend/ - prompts and UI notes
screenshots/ - application screenshots
docs/ - architecture and workflow diagrams

## Demo Links
- Live Demo: https://travelops-ai.lovable.app/
- Video Demo: https://www.youtube.com/watch?v=-joM6X5PmeA
- Portfolio: https://portfolio-sachin-beta.vercel.app/
