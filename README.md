# AI Travel Consultant

## Overview

The **AI Travel Consultant** is an intelligent assistant that simplifies trip planning by recommending flights, hotels, providing destination weather forecasts, and generating a personalized day-by-day travel itinerary.  

Users can input their travel preferences such as destination, budget, dates, and interests. Based on this input, the system fetches real-time data from external APIs and uses a large language model (LLM) to generate a comprehensive travel plan.

## Key Features

- Real-time flight recommendations with pricing and schedule details  
- Hotel suggestions filtered by budget and location  
- Destination weather forecasts using the Open-Meteo API  
- AI-generated day-by-day travel itinerary formatted in Markdown  
- Export itineraries to well-structured PDF files using WeasyPrint  
- Graceful handling of API errors with fallback responses  

### Components
1. **Frontend** – Streamlit interface for interactive conversations and displaying results  
2. **LLM Agent Backend** – Powered by Groq’s LLaMA3-70B-8192 for itinerary generation and orchestration  
3. **External APIs** – 
   - *Amadeus* for real-time flights and hotels  
   - *Open-Meteo* for weather data  
4. **PDF Generator** – Uses WeasyPrint for converting Markdown itineraries into styled PDFs  
5. **Environment Management** – `.env` file to securely store API keys and configuration variables  

### Flow
1. User provides trip preferences (destination, budget, dates, interests).  
2. Backend fetches flight, hotel, and weather data via APIs.  
3. AI Agent synthesizes data and generates a structured Markdown itinerary.  
4. The itinerary is rendered and exported as a PDF report.  


## Challenges Faced

1. **API Integration Reliability:** Managing inconsistent responses or downtime from external APIs.  
2. **Budget Filtering:** Ensuring that recommendations align with user-defined budget constraints.  
3. **Markdown to PDF Conversion:** Maintaining layout consistency during Markdown-to-PDF transformation.  
4. **Structured LLM Output:** Achieving a consistent format in AI-generated itinerary content.  
5. **Multi-Tool Coordination:** Designing an agent capable of seamlessly invoking different API modules.  

## Solutions Implemented

- Added fallback responses to handle API failures without disrupting user experience.  
- Enforced budget constraints using both prompt engineering and post-filtering logic.  
- Designed prompt templates to guide LLM outputs into structured Markdown for clean PDF rendering.  
- Modularized codebase into independent components for flights, hotels, weather, and itinerary management.  
- Implemented tool-invocation logic enabling the LLM agent to dynamically select tasks based on user input.  

## Results and Benefits

- Significant time savings compared to manual itinerary planning.  
- Fully automated end-to-end trip planning workflow.  
- Enhanced reliability with a 98% success rate in API-data workflows.  
- Professional-quality PDF itineraries suitable for sharing or printing.  


## Tech Stack

| Category | Technology |
|-----------|-------------|
| **LLM Backend** | LLaMA3-70B-8192 via Groq API |
| **Frontend** | Streamlit |
| **APIs** | Amadeus (Flights, Hotels), Open-Meteo (Weather) |
| **PDF Generation** | WeasyPrint |
| **Language** | Python |
| **Environment Management** | `.env` (dotenv) |
| **Architecture** | Modular agent design with tool invocation logic |

