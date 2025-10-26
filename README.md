# 🏨 Hotel Booking Agent

A **Hotel Booking Agent** powered by **Google ADK (Agent Development Kit)** and **Model Context Protocol (MCP)**.  
This project demonstrates how intelligent agents can interact with structured data (PostgreSQL DB) to handle natural language hotel search queries — either by **location** or **hotel name** — and be seamlessly deployed to **Google Cloud Run**.

---

## 🚀 Features

- 🔍 **Search Hotels by Location** — Find available hotels in any city or area.
- 🏠 **Search Hotels by Name** — Look up details of a specific hotel.
- 💬 **MCP Integration** — Built on **Model Context Protocol (MCP)** to expose tools for model-based query handling.
- 🧠 **Powered by Google ADK** — Fully developed using the [Google ADK](https://google.github.io/adk-docs/) for agent creation and orchestration.
- 🗄️ **PostgreSQL Database Integration** — Uses **MCP Toolbox for Databases** to interact with the backend PostgreSQL database efficiently.
- 🧪 **Tested via Gemini CLI** — Connected and tested against the MCP server using the [Gemini CLI](https://github.com/google-gemini/gemini-cli).
- ☁️ **Deployed on Cloud Run** — The application runs serverlessly on [Google Cloud Run](https://cloud.google.com/run) for scalability and ease of deployment.

---

## 🧩 Architecture Overview

```plaintext
                ┌──────────────────────────┐
                │     User / Client App     │
                └─────────────┬────────────┘
                              │
                      Natural Language Query
                              │
                ┌─────────────▼────────────┐
                │    Hotel Booking Agent   │
                │  (Built using Google ADK)│
                └─────────────┬────────────┘
                              │
                    Model Context Protocol (MCP)
                              │
          ┌───────────────────┴───────────────────┐
          │                                       │
┌─────────▼──────────┐                  ┌─────────▼──────────┐
│ Search by Location  │                  │ Search by Name     │
└─────────┬──────────┘                  └─────────┬──────────┘
          │                                       │
          ▼                                       ▼
     PostgreSQL Database  ◄───────────────► MCP Toolbox for Databases
```

---

## ⚙️ Technologies Used

| Component | Purpose | Link |
|------------|----------|------|
| **Google ADK** | For building the intelligent agent and defining its behavior | [Docs](https://google.github.io/adk-docs/) |
| **MCP Toolbox for Databases** | To connect and interact with PostgreSQL databases | [GitHub](https://github.com/googleapis/genai-toolbox) |
| **Gemini CLI** | To connect to the MCP server and test agent behavior | [GitHub](https://github.com/google-gemini/gemini-cli) |
| **Google Cloud Run** | To deploy and run the agent on GCP | [Cloud Run](https://cloud.google.com/run) |

---

## 🧠 How It Works

1. The user sends a natural language query like:
   - “Find me hotels near Koramangala, Bangalore.”
   - “Show details of The Leela Palace.”
2. The **Google ADK-based agent** interprets the query.
3. Depending on the context, it invokes one of the MCP tools:
   - `search_by_location`
   - `search_by_name`
4. The **MCP Toolbox for Databases** executes PostgreSQL queries securely.
5. Results are returned, processed, and displayed to the user.
6. The whole workflow runs on **Google Cloud Run**, ensuring scalability.

---

## 🧪 Testing the Agent

To test using **Gemini CLI**, follow these steps:

```bash
# Clone this repository
git clone https://github.com/nischal-hp/Hotel-Booking-ADK-MCP-GCP.git
cd my-agents/hotel-booking-agent

# Connect to MCP server
gemini connect <your-mcp-server-endpoint>

# Run test queries
gemini query "Find hotels in Whitefield"
gemini query "Search for The Oberoi Bangalore"
```

---

## ☁️ Deployment to Google Cloud Run

1. Build and containerize your app:
   ```bash
   gcloud builds submit --tag gcr.io/<project-id>/hotel-booking-agent
   ```
2. Deploy to Cloud Run:
   ```bash
   gcloud run deploy hotel-booking-agent      --image gcr.io/<project-id>/hotel-booking-agent      --platform managed      --region <your-region>      --allow-unauthenticated
   ```
3. Access your deployed service via the Cloud Run URL.

---

## 📄 License

This project is licensed under the MIT License.  
Feel free to fork and modify it for your own experiments with Google ADK and MCP.

---

## 💡 Future Enhancements

- Add **real-time hotel availability** using external APIs.  
- Integrate **payment and booking workflows**.  
- Extend MCP tools for **reviews, pricing, and recommendations**.

---

### 🧭 Author

**Nischal HP**  
Built with ❤️ using Google ADK and Cloud technologies.