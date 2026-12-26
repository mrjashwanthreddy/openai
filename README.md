![Spring AI Lab · Ollama   /   Qdrant   /   Spring AI](docs/cover.svg)

<p align="center"><a href="#how-it-works">How it works</a>　 /　 <a href="#run-locally"><strong>Run locally</strong></a>　 /　 <a href="#try-it">Try it</a>　 /　 <a href="https://github.com/mrjashwanthreddy#selected-projects">All six projects ↗</a></p>

Ask the same question twice, once with a plain chat prompt and once with retrieved context. This Spring Boot project puts **15 controllers** side by side so you can follow how memory, retrieval, streaming and tool calls change a request.

## How it works

```mermaid
flowchart LR
 A["HTTP request"] --> B["Chat controller"]
 A --> C["RAG controller"]
 C <--> D[("Qdrant")]
 B --> E["Spring AI chat client"]
 C --> E
 E --> F["Ollama"]
```

| Start here | What to examine |
| --- | --- |
| [Plain chat](src/main/java/com/openai/controller/ChatController.java) | A message goes directly into the chat client. |
| [Chat memory](src/main/java/com/openai/controller/ChatMemoryController.java) | How a conversation can retain previous turns. |
| [Retrieval](src/main/java/com/openai/controller/RAGController.java) | Compare random, document and web-search routes. |
| [Structured responses](src/main/java/com/openai/controller/StructuredOutputController.java) | Explore how the application shapes a model response. |
| [Evaluation](src/main/java/com/openai/controller/EvaluatorTestingController.java) | Inspect how generated answers are evaluated. |

## Run locally

Use **JDK 21**, Docker Compose and a running Ollama instance. The [configuration](src/main/resources/application.properties) selects Ollama for chat. It also references `OPEN_API_KEY` for the OpenAI integration. Set that exact variable privately in the backend environment. Provider-backed calls may incur charges.

Run from the project root in PowerShell. The H2 override replaces a developer-specific Windows path.

```powershell
ollama pull llama3.2
ollama pull nomic-embed-text
docker compose up -d qdrant
$env:SPRING_DOCKER_COMPOSE_ENABLED = "false"
$env:SPRING_DATASOURCE_URL = "jdbc:h2:file:./data/chat"
.\mvnw.cmd spring-boot:run
```

The commands start only Qdrant from [Compose](compose.yml). Prometheus, Grafana and Jaeger are available separately. Keep the demo local and use synthetic prompts because debug logging is enabled.

## Try it

In another PowerShell window, check [application health](http://localhost:8080/actuator/health) and try a short prompt.

```powershell
$q = [uri]::EscapeDataString("What is a vector database? Give one example.")
Invoke-RestMethod "http://localhost:8080/api/chat?message=$q"
```

The response should be plain text. For the next experiment, inspect the document loader in the retrieval controller and check that the collection has data. Then try `GET /api/rag/document/chat` with a `message` query parameter and a synthetic `username` request header.

**If only retrieval fails**, check Qdrant on gRPC port 6334 and confirm the embedding model is installed. Stop the local container with `docker compose stop qdrant` when finished.

---

[Jashwanth Reddy Karumudi](https://github.com/mrjashwanthreddy) · [LinkedIn](https://www.linkedin.com/in/jashwanth-java-developer/)　 ·　 **[Next · Portfolio →](https://github.com/mrjashwanthreddy/jashwanthreddy-portfolio)**
