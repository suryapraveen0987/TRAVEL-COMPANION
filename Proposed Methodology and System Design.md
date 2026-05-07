# Proposed Methodology / System Design

## 1. Overall Approach

The proposed system aims to develop an AI-powered travel companion using a multi-agent architecture with real-time collaboration and WebSocket streaming. The approach can be summarized as follows:

1. **Data Collection & Integration**
   - Web scraping for transport, hotel, and attraction data
   - API integration with Google Search, Gemini AI, and Unsplash
   - Real-time data processing and caching

2. **Multi-Agent System Design**
   - Specialized agents (Searcher, Planner, Budgeter, Payer) with distinct roles
   - Collaborative negotiation between agents for optimal planning
   - Real-time dialogue and decision streaming to users

3. **Full-Stack Implementation**
   - React frontend with interactive chat and real-time UI
   - FastAPI backend with WebSocket support
   - PDF generation for professional itineraries

4. **User Experience & Evaluation**
   - Intuitive chat interface for travel planning
   - Live agent progress visualization
   - Comprehensive itinerary generation and download

## 2. Algorithms and Techniques

### A. Multi-Agent Collaboration Algorithm
**Agent Negotiation Protocol**: Implements turn-based dialogue between Planner and Budgeter agents using reinforcement learning principles.

**State Representation**: Current budget, available options, user preferences, and negotiation history.

**Action Space**:
- Accept proposal
- Counter with modifications
- Request concessions
- Finalize agreement

**Reward Function**: Based on user satisfaction, budget adherence, and plan quality metrics.

### B. Real-time WebSocket Streaming
**Connection Management**: Persistent WebSocket connections for live agent updates.

**Message Protocol**: Structured JSON messages with phase, status, and display data.

**Streaming States**: thinking → complete → negotiating → finalizing

### C. Data Processing Pipeline
**Transport Search**: Multi-query Google CSE with result filtering and ranking.

**Hotel Scraping**: Selenium automation with dynamic wait strategies.

**Attraction Generation**: Gemini AI with structured prompts for location-based recommendations.

### D. PDF Generation Algorithm
**Layout Engine**: ReportLab with custom styling and table formatting.

**Content Structure**: Transport details, hotel information, attraction schedules, cost breakdowns.

**Dynamic Elements**: QR codes, booking links, and personalized recommendations.

## 3. Block Diagram / System Architecture

### Agent Interaction Flowchart
```
1. User inputs travel requirements (origin, destination, budget, dates)
2. Frontend sends data via WebSocket to AgentEngine
3. SearcherAgent activates:
   - Queries transport APIs (Google CSE)
   - Scrapes hotel data (Selenium + Booking.com)
   - Generates attractions (Gemini AI)
   - Returns structured data
4. PlannerAgent receives data and creates initial plans
5. BudgeterAgent reviews plans and initiates negotiation
6. Agents exchange proposals via dialogue until consensus
7. PayerAgent formats final plans and generates PDF
8. Results streamed back to frontend in real-time
```

### System Component Architecture
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   React Frontend│    │  FastAPI Backend │    │   External APIs  │
│   - ChatWidget  │◄──►│   - Agent Engine │◄──►│   - Gemini AI     │
│   - PhaseDisplay│    │   - WebSocket    │    │   - Google Search │
│   - Real-time UI│    │   - REST API     │    │   - Booking.com   │
└─────────────────┘    └─────────────────┘    │   - Unsplash      │
                                              └─────────────────┘
                                                     │
                                              ┌─────────────────┐
                                              │   AI Agents      │
                                              │   Collaboration  │
                                              │ - SearcherAgent  │
                                              │ - PlannerAgent   │
                                              │ - BudgeterAgent  │
                                              │ - PayerAgent     │
                                              └─────────────────┘
```

## 4. Tools and Technologies

| Component | Tool/Technology | Purpose |
|-----------|----------------|---------|
| Programming Language | Python 3.12 | Core backend implementation |
| Web Framework | FastAPI | REST API and WebSocket server |
| Frontend Framework | React 19 + Vite | Interactive user interface |
| Styling | Tailwind CSS | Responsive design system |
| AI Integration | Google Gemini 2.5 Flash | Agent reasoning and content generation |
| Web Scraping | Selenium WebDriver | Dynamic hotel data extraction |
| Search API | Google Custom Search Engine | Transport and general search |
| Image API | Unsplash API | Destination imagery |
| PDF Generation | ReportLab | Professional itinerary documents |
| Real-time Communication | WebSocket | Live agent progress streaming |
| Animation | Framer Motion | Smooth UI transitions |
| State Management | React Hooks | Frontend state handling |
| Data Processing | Pandas, Requests | API data handling |
| Development Environment | VS Code | Integrated development |
| Version Control | Git | Code collaboration |
| Containerization | Docker (planned) | Deployment consistency |