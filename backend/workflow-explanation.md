# n8n Workflow

Main flow:
1. User submits travel request.
2. Destination extraction and normalization.
3. Weather, country and location APIs.
4. AI agents generate attractions, hotels, budget and itinerary.
5. Generate HTML report.
6. Generate PDF report.
7. Upload PDF to Supabase.
8. Return final response to frontend.

Agents:
- Weather Agent
- Attractions Agent
- Hotels Agent
- Flights Agent
- Budget Agent
- Itinerary Agent
