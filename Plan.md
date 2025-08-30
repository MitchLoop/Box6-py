Voice Agent App Checklist

The following checklist provides step‑by‑step instructions for building a Streamlit‑based voice agent application using OpenAI’s Realtime API and the Agents SDK. Each item is directed at the AI Agent that will develop the app. Follow the steps sequentially and tick them off as you complete them. Citations refer to relevant parts of the official documentation for reference.

Understanding the Realtime API and Agents SDK

 Review core concepts: Read about RealtimeAgent, RealtimeRunner, RealtimeSession, tools, handoffs and guardrails in the Agents SDK guide
openai.github.io
openai.github.io
. Ensure you understand session flow, event handling and how real‑time audio is streamed
openai.github.io
.

 Learn session configuration: Study how to configure the model name, voice, modalities and turn detection settings
openai.github.io
. Familiarize yourself with voice activity detection (VAD), interruptions and history management
openai.github.io
openai.github.io
.

 Understand tools and handoffs: Examine how to declare function tools with @function_tool and attach them to agents
openai.github.io
. Learn how handoffs delegate conversations to specialized agents
openai.github.io
.

 Review guardrails: Read about output guardrails and how to attach them to agents
openai.github.io
. Understand the debounce behavior and when guardrails trigger.

Environment Setup

 Create a Python virtual environment: Run python -m venv .venv and activate it. Install dependencies with pip install "openai-agents[realtime]" streamlit sounddevice websockets fastapi uvicorn. This installs the Agents SDK with realtime support, Streamlit for the UI, audio capture, and a web server.

 Store secrets securely: Add your OpenAI API key to a .env file. Do not expose it in client‑side code. The backend will generate short‑lived client secrets when creating sessions.

Backend Development

 Implement function tools: Create a tools.py module with @function_tool functions for each business operation (e.g. scheduling meetings, summarizing history, translation). Use API Tool connectors when tasks require internal data (e.g. Canva, Calendar). Return clear strings from each tool.

 Define specialized agents: In agents.py, instantiate six RealtimeAgent objects (summary, calendar, research, customer support, translation, small‑talk). Provide specific instructions and attach only the relevant tools. Store each agent’s prompt ID (from your developer dashboard) for later use.

 Create the manager agent: Define a RealtimeAgent named “Manager” with instructions to route user requests. Configure realtime_handoff entries for each specialized agent with appropriate descriptions
openai.github.io
.

 Session factory and client secrets: Write a function that calls the Realtime API /v1/realtime/client_secrets endpoint to generate a client secret for a given prompt ID. Use RealtimeRunner.run() to create a session and session.connect({"api_key": client_secret}) to establish the realtime connection
openai.github.io
.

 Expose FastAPI endpoints:

/start_session – instantiate a session for the manager agent and return a session ID.

/send_audio and /send_message – forward audio chunks or text to session.send_audio()/session.send_message().

/stream_events – open a WebSocket and stream audio, transcript, tool_start/tool_end, handoff, audio_end, audio_interrupted and error events to the frontend
openai.github.io
.

/end_session – clean up session resources when the conversation ends.

 Implement orchestration logic: In the backend, listen for handoff events and switch to the appropriate specialized agent. Preserve conversation history when changing sessions. Alternatively, delegate complex tasks to backend text agents via tools (see delegation through tools)
openai.github.io
.

 Add guardrails: Define output guardrails to detect and block inappropriate or sensitive content. Attach them to each agent and adjust debounceTextLength as needed
openai.github.io
.

 Handle interruptions and history: Implement logic for automatic and manual interruptions via audio_interrupted events and the session.interrupt() method
openai.github.io
. Listen for history_updated events and allow history modification via updateHistory()
openai.github.io
.

Frontend Development (Streamlit)

 Design a minimal UI: Create a Streamlit page with a header (title and controls), a scrollable conversation area and controls for recording audio and sending text. Keep the layout simple and responsive.

 Implement audio capture: Use streamlit-webrtc or a custom component to capture microphone audio in PCM16 format and send it to the backend. Provide a push‑to‑talk button for the user.

 Stream events to the UI: Establish a WebSocket connection to /stream_events. Play audio chunks using streamlit.audio(), append transcripts to the conversation area, and display tool call/handoff notifications. Use session state to maintain conversation context between reruns.

 Provide feedback indicators: Show when the agent is listening, thinking, or speaking. Display the active agent’s name and tool execution status.

Multi‑Agent Orchestration

 Write routing heuristics: Enhance the manager agent with a classification tool or heuristic function to select the correct specialized agent based on the user’s intent. Provide examples in the manager’s instructions to improve LLM routing.

 Configure handoffs: Ensure each specialized agent is reachable via a realtime_handoff from the manager. Test that requests are delegated correctly and responses flow back to the user seamlessly.
openai.github.io

 Preserve conversation history: When switching agents, copy relevant history to the new session so the specialized agent has context. Use the history property and updateHistory() for this purpose
openai.github.io
.

 Integrate tools: Attach the right tools to each agent. Ensure tool calls provide correct arguments and handle approval flows when required (listen for tool_approval_requested events and call session.approve() or session.reject())
openai.github.io
.

 Add guardrails across agents: Reuse guardrails in all sessions to maintain consistent safety policies.

Testing and Deployment

 Write unit and integration tests: Test individual tools, session creation, event streaming and agent handoffs. Simulate typical user interactions to validate audio quality and latency.

 Enable tracing: Use the Agents SDK’s tracing features to visualize agent flows and identify bottlenecks during development and testing.

 Plan for scalability: Deploy the backend with a production ASGI server (e.g. Uvicorn with multiple workers). Ensure WebSocket connections can handle concurrent sessions. Use environment variables to configure model and voice settings per deployment.

 Prepare for future features: Familiarize yourself with new Realtime API capabilities like remote MCP servers, image input, SIP phone support and reusable prompts
openai.com
openai.com
. Plan how to incorporate them into your architecture when needed.

 Iterate based on feedback: After deploying the MVP, collect user feedback, refine agent instructions, and update routing heuristics. Adjust pricing tiers and integrations based on traction milestones.

Use this checklist as the blueprint for building your voice agent application. Complete each task in order, checking off items as you go. Refer to the cited documentation when you need clarification on specific features or configuration options.