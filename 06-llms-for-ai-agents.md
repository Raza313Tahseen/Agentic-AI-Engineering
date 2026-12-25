# 06. LLMs for AI Agents

## 1. Introduction

Large Language Models (LLMs) play an important role in modern Agentic AI systems.

An LLM provides language understanding, reasoning, and decision-making capabilities that help an AI agent understand user instructions and determine what actions should be performed.

However, an LLM alone is not a complete AI agent. It needs additional components such as tools, memory, instructions, and execution mechanisms to perform tasks.

For example:

Imagine building an AI research agent.

The user asks:

"Research the latest developments in Artificial Intelligence and prepare a report."

The LLM helps the agent:

1. Understand the research request.
2. Identify the information required.
3. Create a research plan.
4. Decide which tools should be used.
5. Analyze the retrieved information.
6. Prepare the final report.

The agent's surrounding system manages tool execution, state, and workflow operations.

## 2. Why Do AI Agents Need LLMs?

Traditional software systems generally follow predefined rules and instructions.

LLMs allow modern AI agents to understand flexible natural-language requests and work with unstructured information.

Some important capabilities include:

### 2.1 Natural Language Understanding

LLMs can interpret user instructions written in everyday language.

Example:

"Find three machine learning courses for beginners and compare their features."

The LLM understands the user's objective without requiring a fixed input format.

### 2.2 Reasoning

LLMs can analyze information, compare alternatives, and help determine appropriate next steps.

Example:

An agent receives several search results and uses its LLM to identify which results are relevant to the user's request.

### 2.3 Planning

LLMs can break complex tasks into smaller operations.

Example:

A research task may be divided into searching, collecting information, analyzing findings, and generating a report.

### 2.4 Tool Selection

LLMs can select appropriate tools from the tools made available to them.

Example:

- Use web search to retrieve online information.
- Use Python to perform calculations.
- Use SQL to retrieve database records.

### 2.5 Response Generation

LLMs generate understandable responses based on user instructions, available context, and tool results.

## 3. How LLMs Work Inside an AI Agent

In a modern LLM-based agent, the LLM generally acts as the reasoning engine.

The surrounding agent application manages the execution process.

### Basic Architecture

```text
             User Request
                  |
                  v
               AI Agent
                  |
                  v
             Agent Context
                  |
                  v
                  LLM
                  |
          +-------+-------+
          |               |
          v               v
      Text Response    Tool Request
                          |
                          v
                    Tool Execution
                          |
                          v
                     Tool Result
                          |
                          v
                         LLM
                          |
                          v
                    Final Response
```

The LLM may generate a normal response or request a tool call.

When a tool call is requested, the application executes the corresponding tool, provides the result back to the LLM, and allows it to continue processing.

This interaction may repeat multiple times.

## 4. Popular LLMs Used in AI Agents

Several language models can be used to build AI agents.

### 4.1 GPT Models

GPT models are developed by OpenAI.

They are used for:

- Natural language understanding
- Reasoning
- Tool calling
- Content generation
- Agentic workflows

### 4.2 Gemini Models

Gemini models are developed by Google.

They support capabilities such as:

- Text generation
- Multimodal understanding
- Reasoning
- Function calling
- Long-context processing

### 4.3 Claude Models

Claude models are developed by Anthropic.

They are commonly used for:

- Complex reasoning
- Coding tasks
- Document analysis
- Tool usage
- Agentic applications

### 4.4 Llama Models

Llama is a family of open-weight language models developed by Meta.

They can be used for:

- Text generation
- Reasoning
- Fine-tuning
- Local deployment
- Custom AI applications

### 4.5 Qwen Models

Qwen is a family of models developed by Alibaba.

They offer capabilities for:

- Language understanding
- Coding
- Reasoning
- Multilingual tasks
- Tool calling

### 4.6 DeepSeek Models

DeepSeek provides models designed for tasks such as:

- General language understanding
- Mathematical reasoning
- Code generation
- Complex problem solving

**Note:** Model capabilities, availability, API support, and performance vary by model version.

## 5. Important Factors When Selecting an LLM for AI Agents

Choosing an appropriate model is important because different agent tasks have different requirements.

### 5.1 Reasoning Capability

Some agents require complex reasoning and multi-step decision-making.

For these applications, select a model that performs well on the relevant reasoning tasks.

### 5.2 Tool Calling Support

If an agent needs to interact with external tools, the selected model and API should support the required tool or function-calling capabilities.

### 5.3 Context Window

The context window determines how much information a model can process in a single request.

A larger context window can be useful for agents working with long documents, conversation histories, and multiple tool results.

### 5.4 Response Speed

Agents may make multiple LLM calls during a single task.

Faster response times can improve the overall execution experience.

### 5.5 Cost

Repeated model calls can increase application costs.

Developers should consider the cost of input tokens, output tokens, and other API usage.

### 5.6 Multimodal Capabilities

Some agents need to process images, audio, or video in addition to text.

For these applications, a suitable multimodal model may be required.

## 6. LLM vs Agent Framework

An LLM and an agent framework have different responsibilities.

| Aspect | LLM | Agent Framework |
|---|---|---|
| Purpose | Processes and generates information | Manages agent execution |
| Reasoning | Provides model-based reasoning | Coordinates reasoning and actions |
| Tool calling | Can generate tool-call requests | Executes and manages tool calls |
| Memory | Processes supplied context | Can manage memory and state |
| Workflow | Does not inherently manage the full workflow | Controls task execution |
| Example | GPT, Gemini, Claude | LangGraph, LangChain |

An LLM provides the intelligence component, while an agent framework helps organize and execute the overall system.

## 7. Using Multiple LLMs in an Agent System

An agent system does not always need to use only one LLM.

Different models can be used for different responsibilities.

For example:

| Agent Component | Model Responsibility |
|---|---|
| Research Agent | Understand research tasks |
| Analysis Agent | Analyze collected information |
| Review Agent | Check the generated report |
| Orchestrator | Coordinate task execution |

A system may use different models based on their performance, speed, cost, and capabilities.

However, using multiple models also increases integration complexity and may increase costs.

## 8. Practical Example: LLM-Powered Research Agent

Consider building an agent that researches a topic and generates a report.

**User request:**

"Explain the applications of Generative AI in education."

The execution process:

1. The user submits the request.
2. The agent sends the instructions and request to an LLM.
3. The LLM identifies the research requirements.
4. The LLM requests a web search tool.
5. The application executes the search.
6. The search results are returned to the LLM.
7. The LLM analyzes the information.
8. The agent generates the final report.

### Components Used

| Component | Responsibility |
|---|---|
| LLM | Understanding and reasoning |
| Instructions | Defining agent behavior |
| Web Search | Retrieving information |
| Memory | Maintaining relevant context |
| Agent Framework | Managing execution |

## 9. Limitations of LLMs in Agent Systems

Although LLMs provide important capabilities, they also have limitations.

### 9.1 Hallucinations

LLMs may generate information that sounds correct but is factually incorrect.

### 9.2 Incorrect Tool Selection

An LLM may select an inappropriate tool for a particular task.

### 9.3 Context Limitations

An LLM may struggle when important information is missing or exceeds the available context window.

### 9.4 Unreliable Reasoning

LLMs can make incorrect decisions, especially in complex tasks requiring accurate information.

### 9.5 Model Dependency

An agent's performance may depend heavily on the selected model and its capabilities.

### 9.6 Cost and Latency

Repeated LLM calls can increase execution time and API expenses.

Developers can address these limitations using validation, structured outputs, reliable tools, model evaluation, and human oversight.

## 10. Summary

LLMs are important building blocks of modern Agentic AI systems.

They provide language understanding, reasoning, planning assistance, tool selection, and response generation.

However, an LLM alone does not provide a complete agent system. Additional components such as tools, memory, state management, and execution control are required to build functional AI agents.

Selecting the right model depends on the application's reasoning requirements, tool-calling capabilities, context window, speed, and cost.

## 11. What's Next?

In the next topic, we will learn:

**[07. System Prompts and Instructions](07-system-prompts-and-instructions.md)**

We will understand how system prompts define an AI agent's role, behavior, responsibilities, instructions, and limitations.
