![AI_Powered_Customer_Support_Flow1.png](AI_Powered_Customer_Support_Flow1.png)    

--- 

## TL;DR  

Customer-support teams handle recurring requests about order status, delivery updates, cancellations, and refunds. This project demonstrates how a **conversational AI assistant** can support these workflows by connecting **Anthropic Claude, a Large Language Model (LLM), to application-defined Python tools**.  

The **Streamlit application** uses fictional customer and order records to demonstrate information lookup and simulated support operations. Claude interprets a request and may ask the application to call a tool. The **Python backend** validates the request, applies business rules, and returns a result for Claude to explain.

The project does not access real customer accounts, connect to live shipping or payment services, or process actual refunds. It demonstrates tool use, backend integration, prompt design, and some of the considerations involved in evolving a prototype toward a production system. 

---  

## Project objectives  

This project explores how to:  
- Connect a language model to application functions using tool calling.  
- Separate conversational interpretation from data access and business logic.  
- Demonstrate common customer-support workflows with fictional data.  
- Apply checks and confirmation steps to sensitive operations.  
- Identify the additional safeguards and integrations needed for a production system.  

---  

## The customer-support problem  

Many customer-support requests follow standard patterns: customers ask where an order is, whether it can be cancelled, or whether it qualifies for a refund. An assistant can help demonstrate how these requests might be routed to application tools rather than answered from the language model’s general knowledge alone.

This distinction matters since the model can interpret a request and select a tool, but the application should remain responsible for accessing records, validating inputs, and enforcing operational rules.

---    

## Why Anthropic Claude?

Anthropic Claude provides the language-understanding and tool-use capabilities that make this application more than a conventional rule-based chatbot. Its integration allows users to express customer-support requests in natural language while enabling the application to connect those requests to predefined Python functions and business logic.

The main advantages of using Claude in this application are summarized below:

| Claude capability | Benefit for the application |
|---|---|
| **Natural-language understanding** | Users can ask questions in their own words without navigating predefined commands or menus. |
| **Tool calling** | Claude can identify and request the appropriate backend function to retrieve information or perform a supported operation. |
| **Contextual responses** | Claude uses the results returned by the backend to generate relevant, conversational answers. |
| **Instruction following** | System prompts guide the assistant's behavior and help it follow the intended customer-support workflow. |
| **Python integration** | Claude can interact with existing application functions through structured tool requests, without directly accessing the database. |

By combining these capabilities, Claude acts as the conversational intelligence layer connecting users with the application's backend operations. The Python backend remains responsible for data access, validation, business rules, and execution of sensitive operations.

---  


## Potential Users and Applications

This application is designed to demonstrate how AI-powered customer support can assist different types of users and organizations, including:  

- **Customer-support agents** exploring ways to streamline routine inquiries.  
- **E-commerce businesses and online retailers** considering AI-assisted order support.  
- **Small and medium-sized businesses** learning about customer-service automation.  
- **Customer-service managers** examining how tool-based assistants fit into support workflows.  
- **AI developers and students** learning about Claude, Python, Streamlit, and tool calling.  
- **Software developers** exploring how language models can interact with application functions.  

> **Important:** The current prototype is for demonstration and learning. It is not intended for direct use in live customer-support operations. 

---  

  
## System Architecture

The application consists of four main components:

1. **Streamlit User Interface** — provides the conversational interface and allows users to select the built-in demonstration dataset or upload a custom JSON dataset.
2. **Anthropic Claude** — interprets customer requests and determines whether a direct response or a tool execution is required.
3. **Python Backend** — defines and executes the seven available tools, processes their inputs, and applies business rules.
4. **Simulated Database** — provides fictional customer, order, and shipping information through the built-in dataset or an optional user-uploaded dataset.

Claude does not directly access the database or execute Python functions. Instead, the Python backend manages tool execution and data access, ensuring that business operations remain under application control.

### Main Components

**1. Streamlit — User Interface**

Streamlit provides the web-based conversational interface, allowing users to submit natural-language requests and view the assistant's responses. The sidebar also supports dataset selection, custom JSON uploads, and inspection of the currently active dataset.

**2. Anthropic Claude — Language Model**

Claude acts as the conversational intelligence layer. It interprets user requests, uses the conversation history and available tool descriptions, and determines when a backend operation is needed. It can either generate a direct response or return a structured tool-use request.

**3. Python Backend — Application Logic and Tool Execution**

The Python backend executes Claude's tool requests and applies the relevant business rules. It handles operations such as customer lookup, order retrieval, shipping-status checks, cancellation, and refund eligibility. Sensitive actions require explicit customer confirmation through the conversation.

**4. Simulated Database — Data Layer**

The application uses a built-in fictional dataset by default but also supports optional user-provided JSON datasets. The active dataset supplies the customer and order information used by the backend tools. All data and operations remain within the demonstration environment; no real payments or shipments are processed.

--- 

## Communication Between Components

The following diagram illustrates the main communication flow:  

```  
        ┌──────────────────────────┐
        │          User            │
        │  Asks a support question │
        └────────────┬─────────────┘
                     │
                     ▼
        ┌──────────────────────────┐
        │       Streamlit UI       │
        │  Receives user request   │
        │  Provides dataset upload │
        └────────────┬─────────────┘
                     │
                     ▼
        ┌──────────────────────────┐
        │      Dataset Selection   │
        │                          │
        │  Built-in demo dataset   │
        │           OR             │
        │  Uploaded JSON dataset   │
        └────────────┬─────────────┘
                     │
                     ▼
        ┌──────────────────────────┐
        │     Anthropic Claude     │
        │  Understands the request │
        │  Selects the required tool│
        └────────────┬─────────────┘
                     │
                Tool request
                     │
                     ▼
        ┌──────────────────────────┐
        │      Python Backend      │
        │   Executes the tool      │
        │   Applies business rules │
        └────────────┬─────────────┘
                     │
                Read / Update
                     │
                     ▼
        ┌──────────────────────────┐
        │       Active Dataset     │
        │                          │
        │       Customers          │
        │         Orders           │
        │    Shipping Events       │
        └────────────┬─────────────┘
                     │
                Return data
                     │
                     ▼
        ┌──────────────────────────┐
        │      Python Backend      │
        │   Returns tool result    │
        └────────────┬─────────────┘
                     │
                Tool result
                     ▼
        ┌──────────────────────────┐
        │     Anthropic Claude     │
        │  Generates final answer │
        └────────────┬─────────────┘
                     │
                Final response
                     ▼
        ┌──────────────────────────┐
        │       Streamlit UI       │
        │   Displays response      │
        └──────────────────────────┘
```
_Figure 1 — Simplified system architecture illustrating how a user request is processed through Streamlit, Anthropic Claude, and the Python backend. The application supports both a built-in simulated dataset and an optional user-uploaded JSON dataset. The backend executes the requested operations against the active dataset and returns the results to Claude, which generates the final response._  

#### Architectural Design Considerations

The separation of the user interface, language model, backend logic, and data layer provides several advantages:

- **Separation of responsibilities:** Each component has a clearly defined role.
- **Controlled data access:** The model interacts with application data through predefined tools rather than direct database access.
- **Extensibility:** New tools can be introduced without redesigning the entire conversational interface.
- **Maintainability:** Business rules and database operations remain in the Python backend.
- **Safety:** Sensitive operations can be subject to explicit validation and confirmation.

The architecture is deliberately simple and suitable for demonstrating the fundamental concepts of tool calling. In a production system, the simulated database could be replaced by a persistent database, while the backend could be extended to integrate with real shipping, payment, and customer-management services.

Overall, this architecture demonstrates how a conversational LLM can be connected to existing application logic, transforming a basic chatbot into an assistant capable of retrieving information and performing controlled operations.

---  

## Request and Tool-Execution Workflow  

A typical interaction proceeds as follows:

1. **User request:** A user enters a message, such as “Can you check the shipping status of order 24601?”
2. **Request preparation:** The application sends the conversation, system instructions, and available tool definitions to Claude.
3. **Tool selection:** Claude determines whether it needs information or an operation from the backend and, if so, returns a structured tool request.
4. **Backend execution:** The application dispatches the request to the corresponding Python function.
5. **Data access and validation:** The backend looks up the relevant fictional record and applies the appropriate business rules.
6. **Tool result:** The application sends the backend result back to Claude.
7. **Response generation:** Claude explains the result in natural language, and Streamlit displays it to the user.

**In short:** User request → Claude tool request → backend validation and execution → tool result → Claude response.

> **Note:** This interaction illustrates the distinction between language understanding and application execution: Claude determines what information or operation is needed, while the Python backend performs the actual work. 

---

## Handling Sensitive Operations

Not all support requests are simple information queries. Some requests can change the state of an order, particularly **cancellations and refunds**.

Cancellation and refund requests require more care than information lookups. The intended workflow is to retrieve the order, check the relevant conditions, explain the proposed action, obtain explicit confirmation, and then perform the simulated operation through the backend.

The backend should remain the authority for deciding whether an operation is allowed and for enforcing the application's operational rules. A language model's response should not, by itself, authorize a change to business records.

---    

## Implementation     
 
The application uses the Anthropic Python SDK to communicate with Claude. The API key is loaded from an environment variable rather than being included in the source code.

A system prompt guides the assistant to follow the support workflow, use tools when appropriate, check eligibility, and request confirmation before sensitive actions. Tool definitions describe the operations available to Claude, including their names, purposes, and input parameters. The Python backend implements and dispatches those operations.

The assistant uses **seven tools** to support common customer-service tasks. Each tool is implemented in the Python backend, which handles execution and applies the relevant business rules. The tools operate on the demonstration dataset described in the *Simulated Data* section.  

---

## Simulated Data

The demonstration database contains **10 fictional customer records and 12 order records**. It includes customer contact details, product and order information, shipping statuses, carriers, tracking numbers, estimated delivery dates, and tracking events. It also contains information used to demonstrate refund eligibility and order-cancellation workflows.

The application supports both a **built-in fictional demonstration dataset** and **optional user-provided datasets in JSON format**.

This dataset functionality allows the application to demonstrate how Claude interacts with application-defined tools and how the Python backend retrieves and processes business information without relying on real customer information or external payment or shipping services. Since data is stored in memory, changes made during a session are not retained after the application restarts.

All records are fictional, and no real shipping or payment transactions are performed.

---  

## Testing the Application  

The application was tested using a range of natural-language queries designed to evaluate its main customer-support functionalities and its ability to handle unsuccessful operations. The tests cover customer lookup, order retrieval, shipment tracking, order cancellation, and refund management. Particular attention was also given to negative test scenarios, including unknown customers, non-existent or invalid order identifiers, cancellation requests for already shipped orders, and queries containing insufficient information.  

The project’s example scenarios are intended to demonstrate both **successful workflows** and **cases where the assistant should not proceed**. The following table summarizes the main testing scenarios and the expected behaviour of the assistant:    

| Testing Scenario | Expected behavior |
|---|---|
| Customer lookup | Return matching customer information or explain that no matching customer exists. |
| Order lookup | Return order details or indicate that the order could not be found. |
| Shipment tracking | Show available shipping status, delivery estimates, and tracking events. |
| Order cancellation | Check the order status, explain applicable conditions, and require confirmation before a simulated cancellation. |
| Refund eligibility | Check eligibility and provide the potential refund information available in the application. |
| Refund processing | Verify eligibility and require confirmation before recording a simulated refund. |
| Invalid or unknown identifiers | Explain that the requested customer or order could not be found. |
| Missing information | Ask the user for the information needed to continue. |


These scenarios illustrate the roles of tool selection, backend validation, and business-rule enforcement. For additional example queries and expected responses, see the project’s **Example Queries for Testing the Application** section in the [GitHub repository](https://github.com/micag2025/AI_Customer_Support_Assistant_Anthropic.git).  

---    

## Installation & Setup  

This publication includes a complete [GitHub code repository](https://github.com/micag2025/AI_Customer_Support_Assistant_Anthropic.git) with all source code, configuration files, and test cases.  

This section explains how to install dependencies, configure authentication, and run the application.

### Prerequisites:

- Python 3.10 or later  
- An Anthropic API key  
- Git  

### Clone the repository

```bash
git clone https://github.com/micag2025/AI_Customer_Support_Assistant_Anthropic.git
cd AI_Customer_Support_Assistant_Anthropic
```

### Create and activate a virtual environment  

**Windows:**

```bash
py -m venv .venv
.venv\Scripts\activate
```
**macOS or Linux:**  

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Install dependencies

```bash
python -m pip install -r requirements.txt
```

### Configure the Anthropic API key

Create a `.env` file in the project root:

```env
ANTHROPIC_API_KEY=your_actual_anthropic_api_key
```

The application uses `claude-sonnet-5` as the default model identifier, configured through the ANTHROPIC_MODEL environment variable. If you wish to use a different model, set this variable to a model identifier supported by your Anthropic API account.

---  

## Running the Application

From the project directory, execute:

```bash
python -m streamlit run app.py
```

Streamlit will provide a local URL, typically:

```text
http://localhost:8501
```

Open the URL in a browser to interact with the customer-support assistant.  

---  

## Examples user interface  

The screenshots below illustrate the application’s interface and example customer-support workflows. Additional screenshots demonstrating the application's features, including the use of custom datasets, are available in the [project's GitHub repository](https://github.com/micag2025/AI_Customer_Support_Assistant_Anthropic.git).  
  
### Main Interface   

The following screenshot illustrates the Streamlit interface, including the sidebar and the main chat area.

The sidebar includes a **Data Source** section, allowing users to select the built-in demonstration dataset (the default option) or upload a custom JSON dataset. The **View Active Dataset** section allows users to inspect the currently loaded customer and order records.

The sidebar also provides an overview of the available customer-support functions, including customer lookup, order tracking, cancellations, and refund eligibility checks, as well as a button to clear the conversation.

The main area contains the chat interface, where users can submit requests in natural language and interact with the AI-powered assistant.

![Screenshot_Interface.jpeg](Screenshot_Interface.jpeg)  

---  

### Customer lookup    

The Customer Lookup interface showcases the workflow for retrieving customer information and supporting customer-service interactions through the application.  

![Screenshot_Customer_Lookup.jpeg](Screenshot_Customer_Lookup.jpeg)  

---

### Order Information  

The Order Information interface displays essential order details, such as status, purchased items, and delivery information, to support customer assistance.  

![Screenshot_Order_Information.jpeg](Screenshot_Order_Information.jpeg)

---  

### Shipping and tracking    

The Shipping Tracking interface shows the shipment status, delivery progress, and available tracking information.  

![Screenshot_Shipping_Tracking_Information.jpeg](Screenshot_Shipping_Tracking_Information.jpeg)

---  

### Order Cancellation  

This screenshot illustrates the assistant handling an order-cancellation request and guiding the user though the relevant support interaction.     

![Screenshot_Order_Cancellation.jpeg](Screenshot_Order_Cancellation.jpeg)

---  

### Refund Eligibility (and Processing)  

This screenshot illustrates the assistant evaluating a refund request and displaying the eligibility outcome based on the policy and account context represented in the simulated data. 

![Screenshot_Refund_Eligibility.jpeg](Screenshot_Refund_Eligibility.jpeg)

---  

### Missing required information     

This screenshot shows the application displaying a validation message when required is missing. The assistent prompts the user to provide the necessary details before continuing.   

![Screenshot_Missing_Required_Information.jpeg](Screenshot_Missing_Required_Information.jpeg)

---  

## Safety and Limitations   

The project includes basic safeguards to illustrate responsible tool use, but it is not production-ready. Its main limitations include:

- **Fictional records**: Customer, order, and shipping details are simulated.
- **In-memory storage**: Changes are lost when the application restarts.
- **Simulated transactions**: Refunds do not transfer money, and shipping details are not retrieved from a live carrier.
- **Demonstration safeguards**: Confirmation prompts illustrate a workflow; they do not replace authentication or authorization.
- **Customer identification**: Customer lookup currently supports email addresses, phone numbers, and usernames. Lookup by customer name has not been implemented. When a customer is identified by name alone, the assistant requests an additional identifier to avoid selecting the wrong account. This limitation can be worked around by providing an email address, phone number, or username.
- **Production security and integrations**: A deployed service would require secure data handling, access controls, monitoring, robust validation, persistent storage, and carefully designed integrations with shipping and payment providers.

_**Note:** These limitations are intentional and allow the project to demonstrate AI-powered customer-support workflows without interacting with real customer accounts or financial transactions._

---

## Production Roadmap

The prototype could be extended toward a more reliable and practical customer-support application through the following improvements:

- **Replace in-memory data with a persistent database** to retain customer information, orders, and transaction history across application sessions.
- **Add secure user authentication and role-based permissions** to protect customer data and ensure that only authorized users can perform sensitive operations.
- **Improve customer identification** by introducing customer name lookup with ambiguity handling. When multiple customers share the same name, the assistant should request an additional identifier before retrieving account information.
- **Integrate with shipping providers** to retrieve live tracking information and delivery updates.
- **Integrate with payment services** using appropriate transaction controls to support actual refund processing and transaction management.
- **Add automated tests, monitoring, audit logging, and stronger error handling** to improve reliability, safety, and troubleshooting.
- **Review confirmation, authorization, privacy, and recovery workflows** for every sensitive operation.

These changes would require careful design and testing; they are not provided by the current demonstration.

---  

## Contributing  

Contributions are welcome to improve the AI-Powered Customer Support Assistant with Anthropic Claude:   

1. Fork the GitHub repository.      
2. Create a feature branch:  
   
```bash  
git checkout -b feat/your-feature
```

3. Make and test your changes.    
4. Commit and push your branch.     
5. Open a pull request describing your contribution.  
   
Please follow the repository code style and add tests for significant changes.    

---  

## References  

- [Claude Platform documentation](https://platform.claude.com/docs/en/home)    
- [Anthropic](https://www.anthropic.com/)
- [Streamlit documentation](https://docs.streamlit.io/)    
- [Technical Evaluation Rubric](https://app.readytensor.ai/publications/technical-excellence-in-aiml-and-data-science-publications-an-evaluation-rubric-WsaE5uxLBqnH)  
- [Engage and Inspire: Best Practices for Publishing on Ready Tensor](https://app.readytensor.ai/publications/engage-and-inspire-best-practices-for-publishing-on-ready-tensor-SBgkOyUsP8qQ)
- [The Open Source Repository Guide](https://app.readytensor.ai/publications/best-practices-for-ai-project-code-repositories-0llldKKtn8Xb)
- [Markdown for Machine Learning Projects: A Comprehensive Guide](https://app.readytensor.ai/publications/markdown-for-machine-learning-projects-a-comprehensive-guide-LX9cbIx7mQs9)  

---  

## License  

This project is licensed under the [MIT License](https://github.com/micag2025/AI_Customer_Support_Assitent_Anthropic/blob/242f3dfe9bd3f08c5b536a057b5388810c80be96/LICENSE).  

---  

## Contact  

michelaagostini73@gmail.com

---

## Acknowledgements

Acknowledgements to the  **Ready Tensor developer community** for creating a vibrant ecosystem where AI professionals can share projects, insights, and innovations. This community helps accelerate the advancement of AI technology and supports the development of practical, real-world developer tools.  

---  



  




  


