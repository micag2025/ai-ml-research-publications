
![Screenshot_11-12-2026_9557_app.readytensor.ai.jpeg](Screenshot_11-12-2026_9557_app.readytensor.ai.jpeg)  

---  

## TL;DR

This production-ready evolution of the LangGraph-Orchestrated Research Assistant builds on the initial Ready Tensor prototype with significant upgrades in safety, reliability, and usability. The system now incorporates strong guardrails, including input and output validation, prompt protection, and structured response handling. Observability has been improved through advanced logging, user feedback capture, and performance monitoring, ensuring that both errors and efficiency can be tracked effectively. On the deployment side, the assistant is delivered through a Streamlit application, supported by Docker for reproducible builds and cloud-hosting options that allow for scalable adoption. Finally, comprehensive documentation accompanies the release, offering detailed usage guides, step-by-step walkthroughs, and transparent notes on limitations and safety 

---

## Purpose and Objectives

The primary purpose of this project is to evolve the initial Ready Tensor prototype into a **production-ready LangGraph-Orchestrated Research Assistant**. While the prototype demonstrated feasibility, this work focuses on building the robustness, safety, and usability required for real-world deployments.

The main objectives are:

1. To establish **guardrails** that ensure safe, validated, and reliable agent interactions.
2. To introduce **observability** through structured logging, monitoring, and feedback collection.
3. To provide **comprehensive documentation** for ease of adoption and transparency.
4. To provide a **comprehensive testing suite** to confirm correctness, resilience, and robustness of the system under both normal and adversarial conditions.

---

## Significance of the Research

This work is significant because it moves beyond proof-of-concept implementations of LangGraph systems and demonstrates how to integrate production best practices such as error handling, monitoring, and deployment pipelines. By bridging the gap between prototype and production, the project contributes to the growing field of **agentic AI development** and provides a reference architecture for building safe, reliable, and maintainable AI assistants.

---  

## Tool Overview & Architecture

### System Architecture Goals

The upgraded system transforms the original LangGraph-Orchestrated Research Assistant prototype into a **production-grade, reliable, and user-friendly** multi-agent AI application. Built on **LangChain** and **LangGraph**, it combines structured agent orchestration, strong safety measures, and robust deployment capabilities to handle real-world usage at scale.

The architecture is driven by four primary production-focused goals:
---

### 1. Safety & Reliability Guardrails

The system integrates multiple safeguards to ensure both safe and reliable operation. All inputs and outputs undergo validation to guarantee that only well-structured data is processed. In addition, prompt protection mechanisms are built in to shield the agents from adversarial inputs such as prompt injection attacks. Responses are also constrained to adhere to predefined structures—typically JSON or table-based formats—so that downstream components can consistently parse and use the generated outputs.

---

### 2. Observability & Monitoring

Robust observability features make the system easier to monitor, debug, and improve over time. Enhanced logging captures each agent’s decision-making process, along with request–response cycles and any error events that occur during execution. Users are also able to provide direct feedback, submitting corrections or suggestions for improvements. Furthermore, the system includes instrumentation to collect performance metrics, which can be analyzed to optimize both execution time and accuracy.

---

### 3. Scalable Deployment & Accessibility

The project is designed for flexible and scalable deployment. A Streamlit web application provides an interactive interface that makes the tool accessible even to non-technical users. To ensure reproducibility, Docker support is included, enabling containerized builds that behave consistently across environments. For broader adoption, the system also supports deployment to multiple cloud platforms, allowing it to scale seamlessly as demand increases.

---

### 4. Comprehensive Documentation & Onboarding

To reduce the learning curve, the project ships with comprehensive documentation. Usage guides walk new users through installation and day-to-day interaction with the system. Detailed, step-by-step walkthroughs explain how to perform key tasks and workflows. The documentation also openly addresses the system’s limitations and safety considerations, ensuring transparency around what the tool can and cannot currently do.

---

### Workflow

The production-ready workflow mirrors the original LangGraph orchestration but with added **guardrails and observability hooks** at each stage:

1. **User Input** is validated and preprocessed.
2. **LangGraph State Machine** routes requests to specialized agents (extraction, comparison, enrichment, fact-checking).
3. **Guardrails** filter and constrain outputs before passing them downstream.
4. **Streamlit UI** displays results alongside orchestration diagrams generated via **Mermaid** and **Graphviz**.
5. **Logs & Metrics** are captured for monitoring and future tuning.

---
## Productionizing the Multi-Agent System

### Guardrails

[Guardrails-AI](https://hub.guardrailsai.com/) enforces structured, validated outputs from LLMs.

#### Comparison: Without vs. With Guardrails-AI

| Feature              | Without Guardrails-AI ❌         | With Guardrails-AI ✅               |
|----------------------|------------------------------|-----------------------------------|
| Output format        | Free-form, unstructured text  | Schema-validated JSON             |
| Input flexibility    | High                         | Moderate (requires schema)        |
| Retry on invalid     | No                           | Yes                               |
| Production-safety    | Risk of LLM drift            | Robust                            |
| Dev speed            | Fast                         | Requires setup effort             |

#### Integration Steps

1. Install `guardrails-ai`.
2. Create a `.rail` schema for publication profiling.
3. Update analysis functions (e.g., `PublicationExplorer.analyze_pub1()`, `PublicationExplorer.analyze_pub2()` in `src/explorer.py`).
4. Validate outputs before updating state.

**Validated output includes:**  
- `tools`: Frameworks/libraries extracted from publication  
- `evaluation_methods`: Metrics or strategies described  
- `datasets`: Benchmarks used  
- `task_types`: Types of tasks addressed  
- `results`: Key findings

All fields must be present for validation. Structured, machine-readable JSON enables downstream analytics  
and reproducibility.  

---  

## Testing

The Research Assistant includes a **comprehensive test suite** implemented with `pytest`. These tests confirm correctness, resilience, and robustness of the system under both normal and adversarial conditions.

### Test Organization

1. **Unit Tests**
  Individual components such as `analyze_pub1`, `compare`, and `react_agent_tool` are tested in isolation with mocked LLM responses, ensuring reproducibility.

2. **Integration Tests**
  The Streamlit interface (`app.py`) is tested with `AppTest` to confirm the UI initializes correctly and responds without crashing.

3. **Schema Validation Tests**
  Guardrails-AI `.rail` schemas are tested with both well-formed and malformed JSON to verify strict schema adherence.

4. **Resilience Tests**
  Missing or malformed fields are automatically repaired using fallback mechanisms, guaranteeing that all required fields (`tools`, `evaluation_methods`, `datasets`, `task_types`, `results`) are always present.

### Example Test Cases

1. Ensure generated publication profiles always contain all required fields.
2. Validate that malformed JSON (e.g., missing fields) is recovered into schema-compliant output.
3. Confirm the Streamlit app launches and renders the expected title within 10 seconds.
4.  Verify comparison logic detects dataset usage across two publications.
   
---  

### Observability

Observability is essential for monitoring, tracing, and debugging during real-world deployment. Logging and monitoring use Python’s logging module and node tracing.

#### Key Observability Features

| Feature         | Tool/Technique                       | Purpose                                  |
| --------------- | ------------------------------------ | ---------------------------------------- |
| Structured Logs | Python’s `logging` + JSON formatting | Centralized log collection & readability |
| Tracing         | `uuid` session ID + node info        | Track LLM invocation paths & failures    |

---

#### Implementation Steps 
The implementation begins with the installation of the required logging tools, followed by the creation of a dedicated `logger.py` module. Within this setup, structured logging is introduced through the use of **Loguru**, which provides a cleaner and more flexible logging interface. To improve traceability, each session is assigned a unique **UUID**, allowing logs to be linked back to specific execution runs. Logging is configured to be centralized, capturing events both in the console for real-time feedback and in persistent log files for later analysis. Finally, logging is applied consistently across all major graph nodes, ensuring that system activity can be fully monitored and debugged when needed.

---

### Deployment

The application runs locally via [Streamlit](https://streamlit.io), or can be deployed to cloud platforms (Streamlit Cloud, [Docker](https://www.docker.com/), [Hugging Face Spaces](https://hf.co/spaces)). 

---

# Improvements Over the Prototype

| Feature              | Before (Prototype)             | After (Production)                            |
|----------------------|-------------------------------|-----------------------------------------------|
| Guardrails           | ❌ None                        | ✅ .rail schema with fallback                 |
| Logging              | ⚠️ Basic                       | ✅ Structured logs with timestamps            |
| Output Separation    | ❌ Mixed outputs               | ✅ Separate folders: outputs/profiles/, outputs/comparison/ |
| Validation           | ❌ Ad-hoc                      | ✅ Schema-driven, strict validation           |
| Resilience           | ❌ Fragile                     | ✅ Robust with fallbacks and logs             |
| Deployment           | ❌ Prototype                   | ✅ Docker & cloud ready                       |
| Interface            | ⚠️ Exposed API key             | ✅ Clean sidebar info, no key exposure        |
| Documentation        | ⚠️ Incomplete                  | ✅ README, deployment.md, code docstrings     |

> _Note: "Before" refers to the workflow in the original publication._

---  

## Repository Structure  

```
/Agentic_AI_Developer_Certification_Project3-main
├── LICENSE
├── README.md                  # Project overview and instructions
├── deployment.md              # Deployment guide for various environments
├── Dockerfile                 # Instructions for Docker image config
├── requirements-test.txt      # Development and test dependencies
├── requirements.txt           # Project dependencies 
├── .gitignore                 # Ignored files and folders
├── .env.example               # Example environment file for API keys
├── data/
│   ├── project_1_publications.json  # Sample Ready Tensor dataset
│   ├── sample_publications/         # Input publication `.txt` files
├── docs/
│   ├── Untitled diagram _ Mermaid Chart-2025-07-09-115351.png
│   ├── langgraph_flowchart.mmd
│   ├── publication_flowchart.png
├── examples_screens/                # Streamlit interface screenshots
├── logs/                            # Runtime log output 
│   └── pipeline.log
├── outputs/                         # Validated profiles and comparison results
│   ├── profiles/
│   └── comparisons/
├── src/                             # Source code
│   ├── app.py                       # Main Streamlit App
│   ├── explorer.py                  # LLM-based publication comparison engine
│   ├── generate_flowchart_graphviz.py  
│   ├── generate_flowchart_mermaid.py   
│   ├── loader.py                    # Converts JSON into individual .txt files
│   ├── paths.py                     # Centralized path definitions
│   ├── utils.py                     # Helper functions
│   ├── logger.py                    # Centralized log configuration
│   ├── docs/
│   │   ├── langgraph_flowchart.mmd
│   │   ├── publication_flowchart.png
│   ├── rails/                       # Guardrails XML schemas
│   │   ├── profile_extraction.rail
├── tests/
│   ├── conftest.py                # Reusable fixtures for explorer and sample publications
│   ├── test_app.py                # Checks app entrypoint doesn’t break imports
│   ├── test_explorer.py           # Validates the core pipeline
│   ├── test_guardrails.py         # Ensures Guardrails schema works
├── pytest_output.log 
```
## Installation Instructions
---
## Prerequisites

- Python 3.10+  
- [OpenAI API key](https://platform.openai.com/account/api-keys)  
- [Tavily API key](https://www.tavily.com/)  
- Set as `OPENAI_API_KEY` and `TAVILY_API_KEY` environment variables

---

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/micag2025/Agentic_AI_Developer_Certification_Project3
   cd Agentic_AI_Developer_Certification_Project3
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   # For testing:
   pip install -r requirements-test.txt
   ```
   > _Note: Test dependencies are separated from runtime dependencies._

3. **Set up environment variables**
   - Copy `.env.example` to `.env` and add your OpenAI and Tavily API keys.

4. **(Recommended) Use a virtual environment**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate   # Linux/macOS
   .\.venv\Scripts\activate    # Windows
   ```

---

## Running the Application

1. Ensure `project_1_publications.json` is present in `data/`.
   > _The sample dataset is available in the "Datasets" section of the related publication._

2. Launch the Streamlit app:
   ```bash
   streamlit run src/app.py
   ```
3. Open your browser to the local Streamlit URL (usually http://localhost:8501).

You can now interact with the LangGraph-Orchestrated Research Assistant for Ready Tensor!

---

**Output Locations**

- Validated Profiles: `outputs/profiles/*.json`
- Comparison Reports: `outputs/comparisons/*.json` and `.html`
- Log Files: `logs/*.log`

Download the latest validated profile and log file directly from the Streamlit interface.

---  

**Debugging Guardrails Integration**

Run the app and monitor the terminal for raw vs. validated outputs. The pipeline will:

- Trigger the PublicationExplorer
- Invoke `analyze_pub1` and `analyze_pub2`
- Print both raw and validated outputs in the terminal

---

# Usage Examples

### Example: Validated Profile (Guardrails-AI)

 Sample output in outputs/  when query_type="evaluation_method:

```json
{
  "tools": ["LangGraph", "Microsoft AutoGen"],
  "evaluation_methods": [],
  "datasets": [],
  "task_types": ["AI Agent", "Autonomous Agents", "Multi-Agent System"],
  "results": []
}
```

If `evaluation_methods` is empty, this means the publication lacks evaluation details or the model did not extract any. Guardrails validated the output using the `.rail` schema.

---

### Example: Observability (Logging, Tracing, Monitoring)

Logs are stored in the `/logs` directory, and the system records events with the detail and rigor expected of a production-grade application. Each log entry captures the function, line, module, process, and thread involved, along with precise timestamps. Informative tags such as 📊, 📈, 📝, 🔍, and 🤖 make it easier to quickly distinguish between different types of events. Both raw model responses and validated outputs are logged, ensuring that every stage of the workflow can be audited and traced when necessary.

---

### Example: Deployment (Streamlit Cloud, Docker, CLI)

Before deployment, the system requires that the `outputs/profiles/`, `outputs/comparisons/`, and `logs/` directories exist and are writable. The Streamlit interface provides direct access to validated profiles and logs, which can be downloaded from the user interface for further analysis. For containerized setups, Docker is fully supported, allowing local volumes to be mapped as needed to maintain persistent outputs and logs across environments.

---

### Streamlit App Example

1. Launch the UI:
```bash
streamlit run src/app.py
```
---  

2. Navigate to http://localhost:8501 to access the Research Assistant.

 ![1_Screenshot_improved_initial_StreamLit_interface.jpeg](1_Screenshot_improved_initial_StreamLit_interface.jpeg)


3. Choose two publications from the dropdown menus. Now, the two publications are selected from the Ready Tensor dataset and enter a Query
E.g., “Evaluation Methods” or “Dataset comparisons”.
And the publications are analyzed independently to extract relevant metadata.

![3_Screenshot_improved_Streamlit_example_usage1_processing.jpeg](3_Screenshot_improved_Streamlit_example_usage1_processing.jpeg)

5. Overall final output
Finally, we get a structured response ready for user presentation off of the workflow

![5_Screenshot_improved_message_results_saved_example_usage1.jpeg](5_Screenshot_improved_message_results_saved_example_usage1.jpeg)  

---  

## References
- [LangGraph](https://www.langchain.com/langgraph)
- [LangChain](https://www.langchain.com/langchain)                 
- [Openai API](https://huggingface.co/learn/agents-course/unit2/langgraph/introduction?utm_source=chatgpt.com)
- [Streamlit](https://docs.streamlit.io/)
- [Tavily](https://www.tavily.com/)
- [Pytest](https://docs.pytest.org/en/stable/)
- [Mermaid](https://mermaid.js.org/)
- [Guardrails](https://www.guardrailsai.com/)
- [Ready Tensor Certifications](https://app.readytensor.ai/hubs/ready_tensor_certifications)
- [Technical Evaluation Rubric](https://app.readytensor.ai/publications/WsaE5uxLBqnH)
- [Engage and Inspire: Best Practices for Publishing on Ready Tensor](https://app.readytensor.ai/publications/engage_and_inspire_best_practices_for_publishing_on_ready_tensor_SBgkOyUsP8qQ)

---  

## Contributing
We welcome enhancements and issue reports:

1. Fork the repo
2. Create a feature branch (git checkout -b feature-name)
3. Commit & Push your changes
4. Submit a Pull Request

Please adhere to existing code style and update documentation as needed.

# Future Implementations

We encourage and welcome community contributions to help make this assistant even more robust and versatile. Here are several potential areas for future improvement, along with example contributions for each:

---

### **Integrate Additional LLM Providers**
Expand the system to support multiple large language model backends (e.g., OpenAI, Anthropic Claude, Google Gemini), allowing users to select or compare across different models.
* **Example:** Add support for Anthropic Claude by creating a new API wrapper in `src/utils.py` and updating `explorer.py` to enable backend selection.

---

### **Extend the UI for Richer User Interaction**
Enhance the user interface to provide more flexibility and usability.
* **Example:** Add a sidebar widget for filtering comparison results by publication topic, or implement functionality for uploading new publication files directly via the Streamlit interface.

---

### **Design New Guardrail Schemas for Various Research Domains**
Adapt and extend validation schemas to better handle domain-specific needs.
* **Example:** Create a new `.rail` schema for extracting information from specific types of publications, and update the validation logic in `explorer.py` to accommodate new domain-specific fields.

---

### **Integrate Fine-Tuned or Domain-Adapted LLMs**
Improve accuracy in extraction, summarization, and reasoning tasks by supporting fine-tuned or specialized LLMs.
* **Example:** Add configuration options for loading and selecting fine-tuned models, and develop benchmarking tools to evaluate their performance in the publication profiling pipeline.

---

### **Investigate and Address Missing Evaluation Methods**
Enhance reliability by investigating why the system sometimes fails to extract evaluation methods from publications.
* **Example:**
    * **LLM Extraction Limitations:** The LLM may miss evaluation methods due to vague or implicit phrasing in the source text.
    * **Preprocessing (Truncation):** If publication text is truncated (e.g., `MAX_CHARS = 12000`), key evaluation sections may be omitted from analysis. Improving data preprocessing or LLM prompts could mitigate this issue.
 
    * ---
 
## License  
Licensed under the [MIT License](https://opensource.org/license/mit)  

---  

## Contact

For questions or feedback, please contact the authors:

* chibueze.k.muoneke@gmail.com
* michelaagostini73@gmail.com
* nyajuaya.j.a@gmail.com

---  

## Acknowledgments
This work is part of the Agentic AI Developer Certification program by 
[ReadyTensor](https://readytensor.ai/) Special thanks to the Ready Tensor developer community for guidance and feedback.  

---

