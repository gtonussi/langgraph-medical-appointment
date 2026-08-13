# Medical Appointment Assistant

Demonstration of **LangGraph** and structured LLM outputs to understand natural-language requests for scheduling or cancelling medical appointments. The application classifies each message, extracts appointment details, performs the requested action, and generates a clear response for the patient.

## Goals

This project exemplifies:

- **Intent classification**: Detecting `schedule`, `cancel`, and `unknown` requests
- **Structured outputs**: Using Zod schemas to extract and validate appointment details
- **Conditional routing**: Sending each request to the scheduling, cancellation, or response path
- **Dependency injection**: Keeping LLM and appointment operations behind dedicated services
- **Real API testing**: Exercising the complete workflow through the Fastify HTTP server

## Features

- **Natural-language appointment requests**: Users can write requests in Portuguese or English
- **Professional matching**: The intent prompt maps a professional's name to the available professional ID
- **Date and time extraction**: Relative dates such as today and tomorrow are converted to ISO timestamps
- **Appointment scheduling**: Validates required fields and checks whether a time is available
- **Appointment cancellation**: Requires the professional, patient, and appointment date and time
- **Friendly responses**: Generates a structured response message for success, errors, and unknown requests
- **In-memory data store**: Includes sample professionals and appointments for demonstration purposes

## Architecture

### LangGraph Workflow

```
START -> identifyIntent -> schedule -> message -> END
                      \\-> cancel   -/
                      \\-> message -/
```

The `identifyIntent` node uses OpenRouter to classify the latest user message and extract appointment data. Conditional edges route recognized intents to the appropriate action node. Both action paths then generate a final response through the `message` node; unknown intents go directly to that response node.

### Project Structure

```
src/
  config.ts                         # OpenRouter configuration
  index.ts                          # Fastify server entry point
  server.ts                         # POST /chat HTTP endpoint
  graph/
    graph.ts                        # State schema and LangGraph workflow
    factory.ts                      # Graph and service construction
    nodes/
      identifyIntentNode.ts         # Classify intent and extract details
      schedulerNode.ts              # Validate and book an appointment
      cancellerNode.ts              # Validate and cancel an appointment
      messageGeneratorNode.ts       # Generate the patient-facing response
  prompts/
    v1/
      identifyIntent.ts             # Intent extraction prompt and schema
      messageGenerator.ts           # Response generation prompt and schema
  services/
    appointmentService.ts           # In-memory professionals and appointments
    openRouterService.ts             # Structured OpenRouter LLM client

tests/
  router.e2e.test.ts                # End-to-end scheduling and cancellation tests
```

## Installation

```bash
npm install
```

The project requires Node.js `>= 24.10.0` and uses Node's native TypeScript execution.

## Configuration

Create a `.env` file in the project root with an OpenRouter API key:

```env
OPENROUTER_API_KEY=sk-or-v1-...
```

The application currently uses `arcee-ai/trinity-large-preview:free` through OpenRouter. Model routing and response temperature are defined in `src/config.ts`.

## Usage

### Start the HTTP API

```bash
npm start
```

The server listens on `http://localhost:3000`. Send a question to the `/chat` endpoint:

```bash
curl -X POST http://localhost:3000/chat ^
  -H "Content-Type: application/json" ^
  -d "{\"question\":\"Olá, sou Maria Santos e quero agendar uma consulta com Dr. Alicio da Silva para amanhã às 16h para um check-up\"}"
```

The endpoint requires a JSON body with a `question` string of at least 10 characters. The response contains the graph state, including the detected intent, extracted details, action result, and generated message in the `messages` array.

### Development mode

```bash
npm run dev
```

### Run with LangGraph

```bash
npm run langgraph:serve
```

The graph is registered as `medical_appointments` in `langgraph.json` and is created by `src/graph/factory.ts`.

## How It Works

### 1. Identify Intent Node

The node sends the latest user message and the list of available professionals to OpenRouter. A Zod schema requires the model to return one of three intents and any details it can extract:

- `schedule`: Book a new appointment
- `cancel`: Cancel an existing appointment
- `unknown`: A request outside the supported appointment operations

### 2. Schedule Node

For scheduling requests, the node validates `professionalId`, `datetime`, and `patientName`. It then checks availability and stores the appointment in the in-memory appointment list. The reason defaults to `general consultation` when it is not provided.

### 3. Cancel Node

For cancellation requests, the node validates the same identifying fields and removes the matching appointment from the in-memory list. Cancellation fails when no appointment matches the professional, patient, and exact date and time.

### 4. Message Generator Node

The final node turns the workflow result into a friendly, structured response. It uses the scenario, extracted details, and any action error to generate a message appropriate for a successful action, a failed action, or an unknown intent.

## LangGraph Concepts

### StateGraph

The graph state is defined with Zod and contains the conversation messages, extracted appointment details, intent, action result, and errors:

```typescript
const AppointmentStateAnnotation = z.object({
  messages: withLangGraph(z.custom<BaseMessage[]>(), MessagesZodMeta),
  patientName: z.string().optional(),
  intent: z.enum(["schedule", "cancel", "unknown"]).optional(),
  professionalId: z.number().optional(),
  professionalName: z.string().optional(),
  datetime: z.string().optional(),
  reason: z.string().optional(),
  actionSuccess: z.boolean().optional(),
  actionError: z.string().optional(),
  appointmentData: z.any().optional(),
  error: z.string().optional(),
});
```

### Conditional Routing

After intent identification, the graph routes the state to `schedule`, `cancel`, or `message`. Scheduling and cancellation both continue to `message`, which connects to `END`.

### Structured LLM Responses

`OpenRouterService` uses LangChain's `providerStrategy` with Zod schemas for both intent extraction and response generation. This keeps model output aligned with the data the graph expects.

## Testing Strategy

The end-to-end tests use the Fastify application and real OpenRouter calls. They verify that the complete graph can:

- Schedule an appointment successfully
- Cancel an appointment successfully after it has been scheduled
- Return the expected `intent` and `actionSuccess` values

Run the tests with:

```bash
npm test
```

Or run only the end-to-end suite:

```bash
npm run test:e2e
```

An `OPENROUTER_API_KEY` is required because these tests are integration tests rather than mocked unit tests.

## Key Patterns

### Single Responsibility

- **Graph**: Defines state and workflow routing
- **Nodes**: Perform one workflow transformation each
- **Services**: Encapsulate LLM and appointment operations
- **Prompts**: Define model behavior and structured schemas
- **Server**: Exposes the graph through the HTTP API

### Dependency Injection

The graph factory creates the LLM and appointment services and passes them into the node factories. This keeps nodes independent from service construction and makes the workflow easier to test.

### Validation at Boundaries

Zod schemas validate both model responses and the required fields needed by scheduling and cancellation before any appointment data is changed.

## Learning Objectives

1. Build a LangGraph workflow for a conversational application
2. Route user requests conditionally based on structured intent data
3. Extract typed data from natural-language messages with an LLM
4. Combine LLM processing with deterministic business operations
5. Expose a LangGraph workflow through a Fastify API
6. Test an LLM-powered workflow through its HTTP boundary

## Limitations

- Appointment data is stored in memory and is lost when the process restarts.
- The professional list and sample appointments are defined in code.
- Scheduling and cancellation require an exact professional, patient, date, and time match.
- The application is a demonstration and does not include authentication, persistence, or production medical-system integrations.

## License

MIT
