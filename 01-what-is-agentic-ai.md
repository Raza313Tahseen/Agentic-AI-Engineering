# 01. What Is Agentic AI?

## 1. Introduction

**Agentic AI** is a type of artificial intelligence that can understand a goal, make decisions, plan steps, use tools, and perform tasks with some level of independence.

Unlike traditional AI systems that mainly respond to user inputs, Agentic AI systems can work towards completing a goal through multiple steps.

For example:

Imagine asking an AI system:

"Research the latest developments in Generative AI and prepare a summary."

A traditional AI chatbot might generate a response based on its existing knowledge.

An Agentic AI system could:

1. Understand the research goal.
2. Break the task into smaller steps.
3. Search the internet for relevant information.
4. Analyze the collected information.
5. Organize important findings.
6. Generate a final research report.

This ability to work through multiple steps makes Agentic AI useful for complex tasks.

## 2. Why Do We Need Agentic AI?

Traditional software and basic AI applications often require users to provide instructions for individual operations.

For complex tasks, users may need to:
- Perform multiple steps manually.
- Switch between different applications.
- Collect information from different sources.
- Analyze information separately.
- Combine everything into a final result.

Agentic AI can help automate these workflows by understanding the overall objective and deciding how to approach it.

### Example

**Task:** Find the best-selling smartphones in a particular price range and compare their features.

Without Agentic AI:
- Search for smartphones manually.
- Visit different websites.
- Collect specifications.
- Compare prices.
- Prepare a comparison report.

With Agentic AI:
- Understand the user's requirements.
- Search for relevant smartphones.
- Collect product information.
- Compare specifications.
- Generate a structured report.

## 3. How Does Agentic AI Work?

An Agentic AI system generally follows an iterative process.

### Basic Workflow

1. **Goal Understanding:** Understand what the user wants to accomplish.
2. **Planning:** Break the goal into smaller tasks.
3. **Reasoning:** Decide which actions are required.
4. **Tool Usage:** Use external tools, APIs, databases, or search engines.
5. **Observation:** Examine the results returned by those tools.
6. **Decision Making:** Decide the next action based on the results.
7. **Execution:** Continue performing tasks until the objective is achieved.
8. **Final Response:** Provide the completed result to the user.

### Agentic AI Workflow Diagram

```text
        User Goal
            |
            v
      Goal Understanding
            |
            v
          Planning
            |
            v
         Reasoning
            |
            v
        Tool Usage
            |
            v
        Observation
            |
            v
      Decision Making
            |
            v
       Task Completed?
          /     \
        No       Yes
        |         |
        v         v
     Planning   Final Output
```

The process may repeat several times until the task is completed or the agent determines that it needs additional information or human assistance.

## 4. Main Characteristics of Agentic AI

### 4.1 Autonomy

Agentic AI can perform multiple steps towards a goal without requiring the user to provide instructions for every individual action.

### 4.2 Goal-Oriented Behavior

An agent works towards achieving a specific objective rather than simply generating a response.

### 4.3 Planning

It can divide complex tasks into smaller, manageable steps.

### 4.4 Reasoning

It can use an LLM to evaluate information, make decisions, and determine appropriate next actions.

### 4.5 Tool Usage

It can interact with external tools such as:

- Web search engines
- APIs
- Databases
- Python execution environments
- File systems

### 4.6 Memory

It can store and retrieve relevant information to maintain context across different interactions or tasks.

### 4.7 Adaptability

It can adjust its next actions based on observations, tool results, or unexpected situations.

## 5. Traditional AI vs Generative AI vs Agentic AI

These technologies have different purposes and capabilities.

| Aspect | Traditional AI | Generative AI | Agentic AI |
|---|---|---|---|
| Main purpose | Prediction and classification | Content generation | Goal-oriented task execution |
| Input | Data and features | User prompts | Goals and instructions |
| Output | Predictions | Text, images, audio, etc. | Actions and completed tasks |
| Decision-making | Usually predefined | Primarily response generation | Multi-step decision-making |
| Tool usage | Usually predefined | Depends on integration | Can select and use tools |
| Example | Spam detection | AI chatbot | AI research agent |

**Important:** These categories can overlap. Agentic AI systems commonly use Generative AI models, while traditional machine learning models can also be components of agentic workflows.

## 6. Real-World Applications of Agentic AI

### 6.1 AI Research Agents

Research agents can search multiple sources, collect information, analyze findings, and generate reports.

### 6.2 Customer Support Agents

AI agents can understand customer requests, retrieve relevant information, and interact with business systems to assist customers.

### 6.3 Software Development Agents

Coding agents can analyze requirements, write code, run tests, identify errors, and suggest improvements.

### 6.4 Data Analysis Agents

Data analysis agents can inspect datasets, execute queries, generate visualizations, and explain analytical results.

### 6.5 Personal Assistant Agents

Personal assistant agents can help manage schedules, organize information, and perform tasks through connected applications.

## 7. Advantages of Agentic AI

- **Automation:** Automates multi-step workflows.
- **Efficiency:** Reduces repetitive manual work.
- **Flexibility:** Can adapt actions based on task requirements.
- **Tool Integration:** Connects LLMs with external applications and services.
- **Scalability:** Can support complex workflows across different domains.

## 8. Limitations of Agentic AI

- **Hallucinations:** Agents may generate incorrect information.
- **Cost:** Multiple LLM calls and tool operations can increase costs.
- **Latency:** Multi-step execution may take longer than a simple response.
- **Security Risks:** Improper tool permissions can create security problems.
- **Unreliable Execution:** Agents may choose incorrect actions or fail to complete tasks.
- **Human Oversight:** Important or high-risk operations may require human approval.

## 9. Technologies Used to Build Agentic AI Systems

Some commonly used technologies include:

| Technology | Purpose |
|---|---|
| Python | Programming language |
| LLMs | Reasoning and language understanding |
| LangChain | Building LLM-powered applications |
| LangGraph | Building stateful agent workflows |
| OpenAI API | Accessing language models |
| Groq API | Accessing fast LLM inference |
| Hugging Face | Accessing open-source AI models |
| MCP | Connecting AI applications with external tools and resources |
| FastAPI | Building APIs for AI applications |

## 10. Summary

Agentic AI enables AI systems to work towards goals by planning tasks, making decisions, using external tools, observing results, and performing multiple actions.

It combines language models, reasoning, memory, tools, and workflows to build systems that can handle more complex tasks than simple question-answering applications.

Understanding Agentic AI is the foundation for learning AI agents, tool calling, agentic workflows, LangGraph, multi-agent systems, and MCP.

## 11. What's Next?

In the next topic, we will learn:

**[02. What Are AI Agents?](02-what-are-ai-agents.md)**

We will understand what an AI agent is, its main components, how it operates, and how to build a basic mental model of an agent.
