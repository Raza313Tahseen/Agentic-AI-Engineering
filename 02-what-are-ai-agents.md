# 02. What Are AI Agents?

## 1. Introduction

An **AI Agent** is a system that uses artificial intelligence to understand information, make decisions, and perform actions to achieve a specific goal.

An AI agent receives information from its environment, processes that information, decides what action to take, and then performs the action.

For example:

Imagine an AI agent that helps users find information about the latest AI technologies.

It can:

1. Receive a research request from the user.
2. Understand the user's requirements.
3. Search the internet for relevant information.
4. Analyze the search results.
5. Prepare a summary.
6. Return the final result to the user.

An AI agent can use an LLM as its reasoning engine and connect to external tools to perform tasks.

## 2. How Does an AI Agent Work?

An AI agent generally follows a continuous interaction cycle.

### Basic Agent Working Cycle

1. **Perception:** Receives information from the user or environment.
2. **Processing:** Understands and analyzes the received information.
3. **Decision Making:** Determines what action should be performed.
4. **Action:** Executes the selected action.
5. **Observation:** Examines the result of the action.
6. **Iteration:** Repeats the process if additional actions are required.

### AI Agent Workflow

```text
        User / Environment
                |
                v
          Input / Data
                |
                v
          AI Agent
                |
                v
        Process Information
                |
                v
         Make a Decision
                |
                v
          Perform Action
                |
                v
         Observe Results
                |
                v
         Goal Completed?
             /     \
           No       Yes
           |         |
           v         v
        Continue   Final Output
        Processing
```

This cycle allows an AI agent to interact with its environment and work towards completing a task.

## 3. Main Components of an AI Agent

An AI agent can contain several components depending on its architecture and complexity.

### 3.1 Brain (LLM or AI Model)

The brain is responsible for understanding instructions, processing information, reasoning, and generating decisions.

Common models include:

- GPT models
- Gemini models
- Claude models
- Llama models
- Qwen models

An AI agent does not always require an LLM. Traditional rule-based and machine learning agents can also make decisions.

### 3.2 Instructions

Instructions define the agent's role, responsibilities, objectives, and behavioral rules.

Example:

"You are a research assistant. Search for reliable information about artificial intelligence and prepare a concise report."

Instructions help the agent understand what it should do and how it should behave.

### 3.3 Tools

Tools allow an AI agent to interact with external systems and perform actions.

Examples:

- Web search
- Calculator
- Python execution
- Database queries
- File operations
- External APIs

Without tools, an LLM-based agent may be limited to generating responses using the information available in its context.

### 3.4 Memory

Memory helps an agent retain and retrieve relevant information.

For example, a personal assistant may remember a user's preferred language or previously provided task details.

Common memory types include:

- Short-term memory
- Long-term memory
- Conversation memory
- External memory using databases or vector stores

### 3.5 Planning and Reasoning

Planning helps an agent divide a complex objective into smaller tasks.

Reasoning helps it decide which actions are appropriate based on the available information.

For example, when asked to research a topic, an agent may first identify relevant questions, then search for information, and finally organize the findings.

### 3.6 Environment

The environment is the external system or context with which an agent interacts.

Examples:

- Websites
- Databases
- Computer applications
- APIs
- File systems

The agent receives information from its environment and performs actions that may change the environment.

## 4. Types of AI Agents

AI agents can be classified into different categories based on their decision-making and learning capabilities.

### 4.1 Simple Reflex Agents

Simple reflex agents select actions based on predefined condition-action rules.

They do not maintain an internal history of previous situations.

**Example:** A thermostat that turns on heating when the temperature falls below a predefined value.

### 4.2 Model-Based Reflex Agents

Model-based agents maintain an internal representation of the environment.

They use the current input and information about previous states to make decisions.

**Example:** A robot vacuum that tracks obstacles and previously visited areas.

### 4.3 Goal-Based Agents

Goal-based agents select actions based on a specific objective.

They evaluate possible actions to determine which ones can help achieve the goal.

**Example:** A navigation system that finds a route to a destination.

### 4.4 Utility-Based Agents

Utility-based agents evaluate different possible outcomes using a utility function.

They select actions that maximize the expected usefulness of the result.

**Example:** A route-planning system that considers travel time, distance, and traffic conditions.

### 4.5 Learning Agents

Learning agents improve their behavior through experience and feedback.

They can adapt their decisions based on new information.

**Example:** A recommendation system that improves suggestions based on user interactions.

**Note:** These five categories are classical AI agent classifications. Modern LLM-based agents introduce additional capabilities such as tool calling, memory, and multi-step planning.

## 5. AI Agent vs AI Model vs AI Assistant

These terms are related but have different meanings.

| Aspect | AI Model | AI Agent | AI Assistant |
|---|---|---|---|
| Purpose | Processes input and generates output | Performs actions towards goals | Helps users with tasks |
| Decision-making | Depends on model capabilities | Can make multi-step decisions | Depends on implementation |
| Tool usage | Not necessarily | Can use tools | May use tools |
| Memory | Depends on implementation | Can maintain memory | Can maintain conversation context |
| Example | GPT model | Research agent | AI personal assistant |

An AI model can act as the brain of an AI agent. An AI assistant is a user-facing application that may use one or more agents behind the scenes.

## 6. Example: Building a Simple Research Agent

Imagine creating an AI research agent that searches for information about a given topic.

**User request:**

"Find information about the latest developments in artificial intelligence."

The agent can perform the following operations:

1. Receive the research topic.
2. Understand the request.
3. Select a web search tool.
4. Search for relevant information.
5. Analyze the returned results.
6. Prepare a summary.
7. Return the final report.

### Components Used

| Component | Responsibility |
|---|---|
| LLM | Understands the research request |
| Instructions | Defines the agent's role |
| Search Tool | Retrieves information |
| Memory | Stores relevant context |
| Planning | Determines the research steps |

This example demonstrates how multiple components work together to create an AI agent.

## 7. Advantages of AI Agents

- **Automation:** Perform tasks with reduced manual intervention.
- **Decision Making:** Select actions based on available information.
- **Tool Integration:** Interact with external applications and services.
- **Adaptability:** Respond to changing situations.
- **Task Management:** Handle multi-step objectives.
- **Efficiency:** Reduce repetitive operations.

## 8. Limitations of AI Agents

- **Incorrect Decisions:** Agents may select inappropriate actions.
- **Hallucinations:** LLM-based agents can generate false information.
- **Execution Costs:** Multiple model calls can increase expenses.
- **Security Risks:** External tool access can introduce vulnerabilities.
- **Complexity:** Designing and maintaining reliable agents can be difficult.
- **Limited Context:** Agents may lose relevant information when context or memory is insufficient.

## 9. Summary

An AI agent is a system that observes its environment, processes information, makes decisions, and performs actions to achieve a specific goal.

Its main components can include an AI model, instructions, tools, memory, planning, and an environment.

Understanding AI agents is essential before learning more advanced concepts such as agentic workflows, tool calling, multi-agent systems, and agent orchestration.

## 10. What's Next?

In the next topic, we will learn:

**[03. AI Agents vs LLMs](03-ai-agents-vs-llms.md)**

We will understand the differences between AI agents and large language models, how they work together, and why an LLM alone is not necessarily an AI agent.
