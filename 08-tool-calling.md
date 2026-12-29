# Tool Calling in AI Agents

## 1. What Is Tool Calling?

**Tool Calling** is a capability that allows an AI model to request an external tool or function to perform a specific task.

An LLM can understand questions and generate responses, but it cannot independently access every external service or perform real-world operations.

Tools extend an AI agent's capabilities by allowing it to interact with external systems.

Examples of tools include:

- Web search tools
- Calculators
- Database queries
- File readers
- Weather APIs
- Python execution environments
- Email and calendar services

For example, if a user asks:

```text
What is the current weather in Bangalore?
```

An AI model may not have access to live weather information.

It can request the use of a weather tool. The application executes that tool, receives the result, and provides the result back to the model.

The model can then generate an answer using the retrieved information.

## 2. Why Do AI Agents Need Tools?

LLMs have limitations. They generate responses based on their training and the information provided in their context.

They may not have direct access to:

- Current information from the internet.
- External databases.
- Private files and documents.
- Live application data.
- Mathematical or computational environments.
- External services and APIs.

Tools help overcome these limitations.

| Without Tools | With Tools |
|---|---|
| May not access live information | Can request current information |
| Cannot directly query an external database | Can request database operations |
| Limited to information in its context | Can retrieve additional information |
| Cannot independently execute external functions | Can request functions through an application |
| May struggle with complex calculations | Can use a calculator or code execution tool |

Tools make AI agents more useful because they connect language models with external capabilities.

## 3. How Tool Calling Works

Tool calling generally involves communication between an LLM, an application, and an external tool.

The process follows these steps:

1. **User Request:** The user provides a task.
2. **LLM Processing:** The model understands the request and available tools.
3. **Tool Selection:** The model decides whether a tool is needed.
4. **Tool Request:** The model generates a structured request containing the tool name and arguments.
5. **Tool Execution:** The application or agent framework validates and executes the requested tool.
6. **Tool Result:** The application sends the result back to the model.
7. **Final Response:** The model uses the result to generate a response.

### Tool Calling Workflow

```text
       User Request
             |
             v
        AI Agent
             |
             v
            LLM
             |
             v
      Understand Request
             |
             v
       Need a Tool?
          /     \
        Yes      No
         |        |
         v        v
   Tool Request  Direct
         |       Response
         v
   Application Executes
       the Tool
         |
         v
     Tool Result
         |
         v
      LLM Again
         |
         v
    Final Response
```

**Important:** The LLM requests a tool call. The application or framework actually executes the tool and returns its result.

## 4. Tool Calling Example

Imagine a user asks:

```text
What is 250 multiplied by 48?
```

An AI agent has access to a calculator tool.

The process might look like this:

### Step 1: User Request

```text
What is 250 multiplied by 48?
```

### Step 2: LLM Requests a Tool

The model produces a structured tool request:

```json
{
  "tool": "calculator",
  "arguments": {
    "a": 250,
    "b": 48,
    "operation": "multiply"
  }
}
```

### Step 3: Application Executes the Tool

The application receives the request and calls the calculator function.

### Step 4: Tool Returns the Result

```json
{
  "result": 12000
}
```

### Step 5: LLM Generates the Final Response

```text
250 multiplied by 48 equals 12,000.
```

This is a simple example of how an AI agent uses a tool to complete a task.

## 5. What Is a Tool?

A **tool** is an external function, service, or capability that an AI agent can request through its application.

A tool usually has three important elements:

| Element | Description |
|---|---|
| Name | Identifies the tool |
| Description | Explains what the tool does |
| Parameters | Defines the input required by the tool |

For example, a weather tool might have the following definition:

```json
{
  "name": "get_weather",
  "description": "Get current weather for a city",
  "parameters": {
    "city": "string"
  }
}
```

If the user asks for the weather in Bangalore, the model can request:

```json
{
  "name": "get_weather",
  "arguments": {
    "city": "Bangalore"
  }
}
```

The application executes the corresponding function and returns its result.

The exact tool definition and request format depend on the LLM provider or framework.

## 6. Types of Tools Used in AI Agents

AI agents can use different tools depending on their objectives.

### 6.1 Search Tools

Used to retrieve information from the internet.

Examples:
- Tavily Search
- Google Search APIs
- Other web search services

Use case: An AI research agent searches for information about a technical topic.

### 6.2 Calculator Tools

Used to perform mathematical operations.

Examples:
- Python calculations
- Calculator functions
- Mathematical APIs

Use case: A financial analysis agent calculates percentages and totals.

### 6.3 Database Tools

Used to retrieve, insert, update, or manage database information.

Examples:
- SQLite
- PostgreSQL
- MySQL

Use case: A customer support agent retrieves an order's status from a database.

### 6.4 File Tools

Used to read, create, or process files.

Examples:
- PDF readers
- CSV processors
- Document extraction tools

Use case: A document analysis agent extracts information from uploaded PDFs.

### 6.5 API Tools

Used to communicate with external applications and services.

Examples:
- Weather APIs
- Payment APIs
- Maps APIs

Use case: A travel assistant retrieves information from a maps service.

### 6.6 Code Execution Tools

Used to execute code for calculations, data processing, or other supported operations.

Examples:
- Python execution environments
- Sandboxed code interpreters

Use case: A data analysis agent processes a CSV file using Python.

## 7. Tool Calling vs Function Calling

Tool calling and function calling are closely related concepts.

**Function calling** generally refers to a model requesting a specific function with structured arguments.

**Tool calling** is a broader concept that includes requesting functions and other external capabilities.

| Function Calling | Tool Calling |
|---|---|
| Focuses on requesting functions | Covers a broader range of external capabilities |
| Usually involves structured function arguments | Can involve functions, search, APIs, and other tools |
| Often used for specific operations | Used for different agent capabilities |
| Can be part of tool calling | Can include function calling |

Terminology varies across providers and frameworks. Some platforms use the terms interchangeably.

## 8. Multiple Tool Calling

An AI agent can use multiple tools to complete a complex task.

For example, imagine a user asks:

```text
Research three AI companies and compare their latest products.
```

The agent might use:

1. Search tool to find relevant companies.
2. Search tool to retrieve product information.
3. Web page extraction tool to collect details.
4. Calculator tool to calculate a comparison metric, if needed.
5. LLM to organize the findings into a report.

### Multiple Tool Calling Workflow

```text
             User Request
                   |
                   v
                  LLM
                   |
                   v
             Create Plan
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Search   Search   Search
        Tool     Tool     Tool
          |        |        |
          v        v        v
       Result   Result   Result
          |        |        |
          +--------+--------+
                   |
                   v
              LLM Analysis
                   |
                   v
             Final Report
```

Tools may be called sequentially or in parallel, depending on task dependencies and the application's design.

## 9. Tool Calling in Python

Here is a simple example of how an application can execute a tool requested by an AI agent.

```python
def calculator(a, b, operation):
    if operation == "add":
        return a + b

    elif operation == "subtract":
        return a - b

    elif operation == "multiply":
        return a * b

    elif operation == "divide":
        if b == 0:
            return "Cannot divide by zero"

        return a / b

    return "Unsupported operation"


# Simulated tool request from an AI model
tool_request = {
    "name": "calculator",
    "arguments": {
        "a": 250,
        "b": 48,
        "operation": "multiply"
    }
}

# Application executes the requested tool
if tool_request["name"] == "calculator":
    result = calculator(**tool_request["arguments"])

    print("Tool Result:", result)
```

Output:

```text
Tool Result: 12000
```

This example simulates the application receiving a tool request. It does not make an actual LLM API call.

In a real agent system, the LLM generates the structured request, and the application validates and executes it.

## 10. Tool Calling in Agentic AI Frameworks

Different frameworks provide ways to define and execute tools.

| Framework | Tool Support |
|---|---|
| LangChain | Provides tools and tool integration for LLM applications. |
| LangGraph | Supports tool execution within graph-based agent workflows. |
| OpenAI API | Supports model tool calling through supported API interfaces. |
| Hugging Face | Supports tool integration with compatible models and agent libraries. |
| LlamaIndex | Provides tools for data retrieval and agent applications. |

The implementation differs, but the general idea remains the same: the model requests an action, and the application handles its execution.

## 11. Challenges and Limitations of Tool Calling

Tool calling makes agents more capable, but it introduces additional challenges.

| Challenge | Explanation |
|---|---|
| Incorrect Tool Selection | The model may choose an unsuitable tool. |
| Invalid Arguments | The model may provide missing or incorrect parameters. |
| Tool Failure | An external API or service may be unavailable. |
| Slow Execution | Multiple tool calls can increase response time. |
| Security Risks | Poorly controlled tools may perform unauthorized actions. |
| Incorrect Results | External tools may return incomplete or inaccurate information. |
| Cost | Some tool calls require paid APIs or additional infrastructure. |

### How to Improve Tool Calling Reliability

- Provide clear tool descriptions.
- Validate tool arguments before execution.
- Handle API errors and timeouts.
- Restrict tool permissions.
- Require human approval for sensitive actions.
- Log tool requests and results.
- Test tools with different inputs.

## 12. Key Takeaways

- Tool calling allows an LLM to request external capabilities.
- Tools extend the capabilities of AI agents.
- A tool typically has a name, description, and parameters.
- The LLM generates a structured tool request.
- The application or framework executes the requested tool.
- Tool results are returned to the LLM for further processing.
- Agents can use multiple tools sequentially or in parallel.
- Tool permissions and argument validation are important for security and reliability.

## What's Next?

Now that we understand how AI agents request external tools, let's explore **Function Calling** and how models interact with structured functions.

**Next Topic:** [09. Function Calling](09-function-calling.md)
