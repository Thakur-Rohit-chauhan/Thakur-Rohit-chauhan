![Rohit Chauhan · Backend systems and applied AI](https://raw.githubusercontent.com/r0h17ch/r0h17ch/main/assets/signal-study.svg)

I’m Rohit. I build systems that do their work behind the scenes, from judging a contest submission to turning live speech into suggestions for a call centre agent.

### Selected projects

| Project | What you’ll find inside |
| :--- | :--- |
| **[CodeRunner ↗](https://github.com/r0h17ch/codeRunner)** | A contest platform with separate judges for code submissions, ML notebooks, and packet-analysis challenges. `FastAPI` `RabbitMQ` `PostgreSQL` |
| **[Agent Assist ↗](https://github.com/r0h17ch/agent-assist-pipeline)** | A streaming pipeline that transcribes a call, retrieves relevant context, and sends suggestions back to the agent. `Whisper` `Redpanda` `Qdrant` |
| **[Document Extractor ↗](https://github.com/r0h17ch/Document-Extractor)** | A Python library for reading the text, symbols, and image references tucked inside a Word document. `Python` `DOCX` |

<details>
<summary><b>Follow an audio chunk through Agent Assist</b></summary>

1. The browser streams audio to a FastAPI gateway over a WebSocket.
2. A worker picks up the audio from a Kafka topic, transcribes it with Whisper, and publishes the text.
3. A second worker stores the turn in Redis, retrieves context from Qdrant, and calls a language model.
4. The gateway streams the resulting suggestion back to the agent.

[Explore the pipeline diagram and workers →](https://github.com/r0h17ch/agent-assist-pipeline#architecture-overview)

</details>
