
# Vera AI — Magicpin AI Challenge

Vera AI is a stateful, context-aware conversational bot developed for the Magicpin AI Challenge to simulate intelligent customer and merchant engagement in a local commerce environment.

Built using Python, FastAPI, and deterministic conversational logic, Vera integrates context management, event processing, personalized response generation, and scenario-based testing through a standardized HTTP API.

---

## Business Problem

Local commerce platforms need to engage customers, understand merchant requirements, recommend relevant offers, and facilitate effective business interactions.

Traditional rule-based communication can become repetitive or inconsistent when conversation context and business information are not maintained.

Vera AI addresses this challenge through structured conversation management, contextual response generation, and business-oriented engagement logic.

---

## Project Objectives

- Develop a conversational bot inspired by Magicpin's local commerce ecosystem.
- Maintain context across multiple customer and merchant interactions.
- Generate relevant responses based on available business information.
- Process interaction events through standardized HTTP APIs.
- Implement structured and reproducible conversational behaviour.
- Evaluate bot performance using local testing, batch testing, and judge simulation.

---

## Key Features

### Conversational Intelligence

- Stateful conversation management
- Context-aware customer and merchant interactions
- Deterministic response generation
- Multi-turn conversation handling
- Structured response generation

### Business Engagement

- Merchant-specific communication
- Context-based offer selection
- Customer and merchant information processing
- Merchant performance-based responses
- Category-aware engagement logic

### Backend Engineering

- FastAPI-based HTTP endpoints
- Pydantic request models
- JSON-based communication
- Event-driven interaction processing
- In-memory context and conversation storage
- Interaction tracking
- API health monitoring

### Testing and Evaluation

- Local API testing
- Batch-based scenario evaluation
- Judge simulation
- Dataset-driven interaction scenarios
- Challenge-specific evaluation infrastructure

---

## System Architecture

```mermaid
flowchart TD
    A[User or Challenge Simulator] --> B[FastAPI HTTP Endpoints]
    B --> C[Pydantic Request Models]
    C --> D[Context Management]

    D --> E[Merchant Information]
    D --> F[Customer Information]
    D --> G[Category and Trigger Context]

    E --> H[Conversation State]
    F --> H
    G --> H

    H --> I[Deterministic Engagement Logic]
    I --> J[Offer and Response Selection]
    J --> K[Structured Bot Response]
    K --> A

    L[Local and Batch Tests] --> B
    M[Judge Simulator] --> B
    N[Dataset and Example Scenarios] --> L
```

---

## Technology Stack

| Component | Technologies |
|---|---|
| Programming Language | Python |
| Backend Framework | FastAPI |
| Request Modelling | Pydantic |
| API Communication | HTTP APIs, JSON |
| Application Server | Uvicorn, ASGI |
| Conversation Engine | Deterministic Rule-Based Logic |
| State Management | In-Memory Dictionaries and Sets |
| Event Processing | Context and Trigger-Based Workflows |
| Text Processing | Python Regular Expressions |
| Testing | Python Testing Scripts, Batch Testing |
| Evaluation | Judge Simulator |
| Version Control | Git, GitHub |

---

## Context Management

Vera maintains structured contextual information across four supported scopes.

| Context Scope | Purpose |
|---|---|
| Category | Category-specific business information |
| Merchant | Merchant identity, offers, and available performance information |
| Customer | Customer-specific information and interaction context |
| Trigger | Events that initiate or influence engagement |

Incoming context is stored and used by the conversation engine to generate relevant responses rather than treating every interaction independently.

The application maintains conversation state and interaction-tracking information in memory during execution.

---

## REST API Endpoints

The application implements the following endpoints as required by the challenge protocol.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/context` | Receive and maintain structured context information |
| POST | `/v1/tick` | Process interaction events and available triggers |
| POST | `/v1/reply` | Process incoming conversation messages |
| GET | `/v1/healthz` | Application health check |
| GET | `/v1/metadata` | Retrieve bot metadata |

The HTTP-based architecture enables the bot to communicate with external systems and challenge evaluation environments through structured interfaces.

---

## Bot Workflow

1. Receive category, merchant, customer, or trigger information.
2. Store the received context in the application's state.
3. Process an incoming message or interaction event.
4. Retrieve relevant merchant and customer information.
5. Apply deterministic engagement and response-selection logic.
6. Select relevant offers or business information when applicable.
7. Generate a context-aware response.
8. Return the structured response through the corresponding HTTP endpoint.

---

## Example Interaction

The following is an illustrative scenario demonstrating the intended business use case of Vera AI.

| Stage | Interaction |
|---|---|
| Input Context | A local restaurant has active promotional offers and customer engagement information. |
| Interaction Event | A customer engagement opportunity becomes available. |
| Context Processing | Vera retrieves the relevant merchant, customer, category, and offer information. |
| Decision Logic | The bot selects an appropriate engagement response using available business context. |
| Generated Response | A relevant promotional or conversational message is produced. |
| Conversation Continuity | Subsequent interactions can use the maintained conversation state. |

This example illustrates the workflow rather than representing a recorded API response or verified evaluation result.

---

## Project Structure

```text
magicpin-ai-challenge/
│
├── dataset/
├── examples/
├── expanded/
│
├── app.py
├── batch_test.py
├── local_test.py
├── judge_simulator.py
│
├── challenge-brief.md
├── challenge-testing-brief.md
├── engagement-design.md
├── engagement-research.md
│
├── requirements.txt
├── .gitignore
└── README.md
```

### Repository Components

| File or Directory | Description |
|---|---|
| `app.py` | FastAPI application, state management, and conversational logic |
| `dataset/` | Challenge-related interaction data |
| `examples/` | Example interaction scenarios |
| `expanded/` | Additional scenario resources |
| `local_test.py` | Local application and API testing |
| `batch_test.py` | Batch-based interaction evaluation |
| `judge_simulator.py` | Challenge evaluation simulation |
| `challenge-brief.md` | Challenge requirements |
| `challenge-testing-brief.md` | Testing and evaluation guidelines |
| `engagement-design.md` | Engagement strategy and design documentation |
| `engagement-research.md` | Supporting engagement research |
| `requirements.txt` | Python dependencies |

---

## Installation and Setup

### Prerequisites

- Python 3
- pip
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/charvi94/magicpin-ai-challenge.git
cd magicpin-ai-challenge
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Environment

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Start the FastAPI Application

```bash
uvicorn app:app --host 0.0.0.0 --port 8080
```

The application runs at:

```text
http://localhost:8080
```

### Interactive API Documentation

Explore and test the API endpoints through FastAPI's interactive documentation:

```text
http://localhost:8080/docs
```

### Health Check

```text
http://localhost:8080/v1/healthz
```

### Bot Metadata

```text
http://localhost:8080/v1/metadata
```

---

## Testing and Evaluation

The repository includes testing scripts, example datasets, and a judge simulator to evaluate the application's behaviour under different interaction scenarios.

### Testing Infrastructure

| Component | Evaluation Purpose |
|---|---|
| `local_test.py` | Verify local application behaviour and API interactions |
| `batch_test.py` | Evaluate multiple interaction scenarios |
| `judge_simulator.py` | Simulate the challenge evaluation environment |
| `dataset/` | Provide interaction contexts and scenarios |
| `examples/` | Support example-driven evaluation |
| `challenge-testing-brief.md` | Define challenge-specific evaluation requirements |

### Validation Areas

- API endpoint functionality
- Request structure and validation
- Context storage and retrieval
- Merchant and customer identification
- Offer-selection behaviour
- Conversation state management
- Trigger processing
- Response relevance and consistency
- Multi-turn conversation continuity
- Compliance with the challenge protocol

Start the FastAPI application before running tests that communicate with the HTTP endpoints.

Refer to the individual testing scripts and `challenge-testing-brief.md` for their specific arguments, execution steps, and expected behaviour.

---

## Engineering Decisions

### 1. Deterministic Conversation Engine

Vera uses deterministic conversational logic instead of relying on unrestricted LLM-generated responses.

This supports:

- Predictable behaviour
- Reproducible evaluation
- Easier debugging
- Greater control over business rules
- Consistency across similar interaction scenarios

### 2. Stateful Architecture

Context and conversation information are maintained across interactions using in-memory state.

This allows the bot to access previously received merchant and customer information and maintain continuity throughout an interaction.

### 3. Structured API Integration

FastAPI and Pydantic provide structured request models and a standardized communication interface.

The API-first approach makes the application easier to integrate with external evaluation systems and business workflows.

### 4. Business-Aware Response Generation

The response-selection logic uses available merchant information, customer context, promotional offers, categories, and interaction triggers.

This demonstrates how conversational applications can incorporate business data rather than generating generic responses.

### 5. Scenario-Based Testing

Local tests, batch evaluation, and judge simulation provide a systematic approach to examining bot behaviour.

These resources support reproducible evaluation and help identify inconsistencies across interaction scenarios.

---

## Business Applications

The project explores concepts applicable to:

- Conversational commerce
- Customer engagement automation
- Merchant engagement platforms
- Context-aware business messaging
- Promotional offer communication
- Digital shopping assistants
- Customer support workflows
- Event-driven business automation
- API-based enterprise integrations

---

## Skills Demonstrated

- Python backend development
- FastAPI application development
- REST API integration
- Pydantic request modelling
- Stateful conversation management
- Context-based decision logic
- Business workflow automation
- Event-driven interaction processing
- Scenario-based testing
- Debugging and verification
- Business problem-solving
- Technical documentation

---

## Limitations

- The current system relies on deterministic conversational rules rather than an LLM.
- Conversation state is maintained in memory and is not persistent across application restarts.
- The bot operates using available contextual information and challenge interaction scenarios.
- Production-scale concurrency, security, authentication, and deployment require further development.
- The application is a challenge prototype and is not an official Magicpin product.

---

## Future Improvements

- LLM-powered natural language understanding
- Retrieval-Augmented Generation for grounded business information
- Persistent conversation storage using PostgreSQL or Redis
- Integration with real-time merchant and product APIs
- Enhanced personalized recommendations
- Automated conversational quality evaluation
- Comprehensive regression testing and CI/CD
- Improved authentication and access control
- Monitoring, observability, and error handling
- Cloud-based deployment

---

## Author

**Charvi Anand**

B.Tech — Electronics and Communication Engineering  
Jaypee Institute of Information Technology, Noida

- GitHub: https://github.com/charvi94
- LinkedIn: https://www.linkedin.com/in/charvi-anand-03b04a282/

---

Developed as a submission for the Magicpin AI Challenge, demonstrating business-oriented conversational automation, backend engineering, API integration, contextual decision-making, and scenario-based testing.
