# AI Data Agent | Multi-Agent Enterprise Research & Analytics

An intelligent, multi-agent system that brings together enterprise data, external research, and analytical reasoning to generate actionable business insights.

The **AI Data Agent** is designed to simplify complex business research by breaking down user queries into smaller tasks and delegating them to specialized AI agents. Instead of manually navigating multiple data sources, users can interact with a single system to retrieve internal information, investigate external developments, generate visualizations, and receive synthesized recommendations.


This project explores how agentic AI can transform traditional data workflows into more intelligent, automated decision-support systems.

---

## 🧩 System Architecture

The application is built using **LangGraph**, which provides the orchestration layer for coordinating agents, managing workflow state, and determining the sequence of execution.

### Agent Workflow

```text
START
  |
  v
Planner
  |
  v
Executor
  |
  +-------------------+--------------------+
  |                   |                    |
  v                   v                    v
Web Researcher   Cortex Researcher    Chart Generator
  |                   |                    |
  +-------------------+--------------------+
                      |
                      v
               Chart Summarizer
                      |
                      v
                 Synthesizer
                      |
                      v
                     END
```

### Components and Responsibilities

| Agent | Responsibility | Implementation |
|---|---|---|
| **Planner** | Understands the user's request and breaks it into actionable subtasks. | LangGraph-based task planning |
| **Executor** | Coordinates the workflow and determines which agents need to execute each task. | Conditional routing and state management |
| **Web Researcher** | Retrieves relevant external information to supplement internal business data. | Tavily Search API |
| **Cortex Researcher** | Extracts information from enterprise datasets and searches relevant business documents. | Snowflake Cortex Analyst & Cortex Search |
| **Chart Generator** | Converts analytical outputs into visual representations to identify patterns and trends. | Python REPL Tool |
| **Chart Summarizer** | Interprets generated visualizations and translates observations into meaningful insights. | LLM-based summarization |
| **Synthesizer** | Consolidates findings from different agents into a structured response with business recommendations. | LangChain + LLM |

---

##  Example: From Business Query to Actionable Insights

### Business Query

Identify all pending deals, research regulatory developments that could impact each customer, and use historical meeting notes to formulate relevant value propositions.

### How the Agent Processes the Request

1. **Task decomposition:** The Planner identifies the information required and breaks the request into individual research tasks.
2. **Internal data retrieval:** The Cortex Researcher retrieves pending deal information and relevant customer meeting notes from Snowflake.
3. **External research:** The Web Researcher investigates regulatory developments relevant to each customer's industry.
4. **Analytical exploration:** The Chart Generator creates visual representations wherever quantitative analysis adds value.
5. **Insight generation:** The Synthesizer connects customer-specific information with external developments to formulate tailored recommendations.

### Illustrative Output

The final response brings together deal information, relevant regulatory context, and potential business opportunities.

| Customer | Deal Value | Potential Regulatory Impact | Suggested Value Proposition |
|---|---:|---|---|
| GrowthStart Up | $100,000 | Evolving data privacy and cybersecurity requirements | Position secure APIs, encryption, and compliance-oriented data infrastructure. |
| HealthTech Solutions | $120,000 | Healthcare data interoperability and security requirements | Highlight secure data handling and healthcare-focused integration capabilities. |
| UpgradeNow Corp | $65,000 | Emerging AI governance and compliance expectations | Emphasize transparent analytics, governance controls, and responsible AI capabilities. |

*Note: Customer names and outputs above are illustrative examples.*

---

## ⚙️ Technology Stack

| Layer | Technologies |
|---|---|
| Agent Orchestration | LangGraph |
| LLM Framework | LangChain, OpenAI API |
| Enterprise Data Platform | Snowflake |
| Structured Data Analysis | Snowflake Cortex Analyst |
| Enterprise Search | Snowflake Cortex Search |
| External Information Retrieval | Tavily API |
| Data Visualization | Python REPL Tool |
| Observability | OpenTelemetry |
| Evaluation Framework | TruLens |

---

## 📊 Evaluation & Performance

The workflow incorporates **TruLens** to evaluate response quality and understand the effectiveness of the retrieval and reasoning pipeline.

The following metrics were observed during evaluation:

| Metric | Observed Score | What It Measures |
|---|---:|---|
| Answer Relevance | 0.88 | How closely the generated response addresses the original business query. |
| Context Relevance (with CoT) | 0.69 | The relevance of retrieved context used during response generation. |
| Average Latency | ~154 seconds | Average end-to-end execution time across the multi-agent workflow. |

These metrics provide an initial baseline for assessing response quality and identifying opportunities to improve retrieval, agent coordination, and execution efficiency.

---

## 🛠️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/AMG2101/ai-data-agent-build-eval.git
cd ai_data_agent
```

### 2. Set Up a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows**
```bash
venv\Scripts\activate
```


### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project directory:

```dotenv
OPENAI_API_KEY=your_openai_key
TAVILY_API_KEY=your_tavily_key

SNOWFLAKE_USER=your_username
SNOWFLAKE_PASSWORD=your_password
SNOWFLAKE_ACCOUNT=your_account_identifier

TRULENS_OTEL_TRACING=trulens_otel_tracing
```

Replace the placeholders with your respective credentials.

### 5. Run the Application

Execute the workflow using the project's main entry point and configured environment.

---

## 🎓 Learning & Development

This project was developed as part of the **Building and Evaluating Data Agents by DeepLearning.AI**.

The implementation provided hands-on exposure to:

- Designing multi-agent workflows using LangGraph.
- Connecting LLMs with enterprise data sources.
- Combining structured data retrieval with external web research.
- Managing agent state and conditional execution.
- Building evaluation and observability into AI applications.
- Translating analytical outputs into business-oriented recommendations.


---

## 🚀 Key Takeaways

Building this project reinforced an important idea: the value of AI in enterprise environments goes beyond generating responses to natural-language queries.

The real opportunity lies in connecting fragmented information sources, enabling contextual reasoning, and helping business users move from raw data to informed decisions.

A few areas that particularly stood out:

- **Agent specialization:** Breaking complex workflows into focused responsibilities makes the system more modular and extensible.
- **Contextual intelligence:** Combining internal customer information with external developments enables more relevant business insights.
- **Evaluation matters:** Agentic systems need measurable evaluation frameworks to assess the quality and reliability of their outputs.
- **Business-first AI:** The ultimate objective is not simply retrieving information, but making that information useful for business decisions.

As AI-native data products evolve, I am particularly interested in exploring how autonomous agents can make enterprise analytics more accessible, proactive, and decision-oriented.

---

## 👩‍💻 About

**Amisha**

Associate Product Manager | American Express

Interested in the intersection of product management, data analytics, and artificial intelligence, with a focus on building intelligent products that solve real-world business problems.

**Areas of Interest:** Data Products · Agentic AI · Enterprise SaaS · AI-powered Decision Intelligence

