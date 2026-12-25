# System Prompts and Instructions

## 1. What Are System Prompts?

A **system prompt** is a set of instructions that guides how an AI model should behave when performing a task.

It defines the AI's role, objectives, behavior, rules, limitations, and expected response format.

In Agentic AI systems, system prompts help guide an AI agent's decisions, tool usage, and task execution.

For example, a research agent might receive instructions to:

- Act as an AI research assistant.
- Understand the user's research question.
- Search for reliable information using available tools.
- Avoid making up facts.
- Summarize findings clearly.
- Mention when information cannot be verified.

System prompts provide direction to the AI agent throughout its task.

## 2. Why Are System Prompts Important for AI Agents?

An AI agent may have access to an LLM, tools, memory, and other capabilities. However, it needs instructions to understand how these components should be used.

System prompts help agents:

1. **Define their role:** Explain what the agent is responsible for.
2. **Understand objectives:** Describe what the agent should accomplish.
3. **Guide decision-making:** Provide rules for choosing appropriate actions.
4. **Control tool usage:** Explain when available tools should be used.
5. **Set boundaries:** Define what the agent should avoid.
6. **Structure responses:** Specify how the final answer should be presented.
7. **Handle failures:** Explain what to do when information or tools are unavailable.

Without clear instructions, an agent may produce inconsistent or irrelevant results.

## 3. System Prompt vs User Prompt

System prompts and user prompts serve different purposes.

| System Prompt | User Prompt |
|---|---|
| Defines how the AI should behave | Defines what the user wants |
| Provides role and instructions | Provides a task or question |
| Usually applies across the task or conversation | Usually changes with each request |
| Defines rules and constraints | Provides task-specific input |

**Example:**

System prompt:

```text
You are an AI research assistant.

Your responsibilities:
- Research topics using available search tools.
- Use reliable information.
- Do not invent facts.
- Present findings in a clear format.
```

User prompt:

```text
Research the latest developments in artificial intelligence.
```

The system prompt defines how the agent should work, while the user prompt tells it what to do.

The exact instruction hierarchy and terminology can vary between AI platforms and frameworks.

## 4. Main Components of a System Prompt

A well-designed system prompt usually contains several important elements.

### 4.1 Role

Defines the identity or responsibility of the agent.

Example:

```text
You are an AI research assistant.
```

### 4.2 Objective

Explains what the agent is expected to accomplish.

Example:

```text
Your objective is to research user questions
and prepare accurate, easy-to-understand reports.
```

### 4.3 Context

Provides relevant background information.

Example:

```text
You help users understand technical topics
related to Artificial Intelligence and Machine Learning.
```

### 4.4 Behavior Rules

Defines how the agent should behave.

Example:

```text
- Be clear and accurate.
- Use simple language.
- Avoid unnecessary information.
- Ask for clarification when the task is unclear.
```

### 4.5 Tool Usage Instructions

Explains which tools are available and when to use them.

Example:

```text
You have access to a web search tool.

Use it when the user requests current information
or when reliable external sources are needed.
```

Remember: The LLM can request a tool call, but the application or agent framework is responsible for executing the tool.

### 4.6 Constraints and Safety Rules

Defines the agent's boundaries.

Example:

```text
- Do not invent facts or sources.
- Do not expose confidential information.
- Do not perform restricted actions.
- Report uncertainty when information is incomplete.
```

### 4.7 Output Format

Defines how the final response should be structured.

Example:

```text
Present research results using:

1. Introduction
2. Key Findings
3. Important Details
4. Conclusion
5. Sources
```

### 4.8 Failure Handling

Explains what the agent should do when it cannot complete a task.

Example:

```text
If a search tool fails:
- Do not pretend the search was successful.
- Explain that the information could not be retrieved.
- Suggest an alternative approach when appropriate.
```

## 5. How System Prompts Work in an AI Agent

A system prompt provides instructions that the LLM uses when processing a task.

A simplified process looks like this:

```text
        System Instructions
                |
                v
          User Request
                |
                v
          AI Agent
                |
                v
          LLM Processing
                |
                v
       Select an Appropriate Action
                |
        +-------+-------+
        |               |
        v               v
    Tool Request    Direct Response
        |
        v
   Tool Execution
        |
        v
    Tool Result
        |
        v
   LLM Processes Result
        |
        v
    Final Response
```

The system prompt guides the LLM throughout this process. It does not independently execute tools or guarantee that the agent will always follow every instruction.

## 6. Example: System Prompt for a Research Agent

Consider an AI research agent that searches the web and prepares reports.

A possible system prompt:

```text
You are an AI Research Agent.

OBJECTIVE:
Research the user's questions and provide
accurate, useful, and well-structured reports.

INSTRUCTIONS:
1. Understand the user's research objective.
2. Break complex research tasks into smaller steps.
3. Use available search tools when external
   information is required.
4. Prefer reliable and relevant sources.
5. Review retrieved information before using it.
6. Never invent facts, statistics, or sources.
7. Clearly identify uncertain information.

TOOL USAGE:
- Use the search tool to retrieve external information.
- Do not claim a tool was used unless it was executed.
- If a tool fails, explain the problem.

OUTPUT FORMAT:
1. Research Overview
2. Key Findings
3. Supporting Information
4. Conclusion
5. Sources

BEHAVIOR:
Use clear and simple English.
Keep the response relevant to the user's question.
```

This prompt gives the research agent a clear role, objective, tool instructions, boundaries, and output structure.

## 7. Best Practices for Writing System Prompts

Writing effective system prompts is an important part of building reliable AI agents.

### 7.1 Be Clear and Specific

Avoid vague instructions.

Instead of:

```text
Help the user with research.
```

Use:

```text
Research the user's topic using available sources
and provide a summary supported by relevant evidence.
```

### 7.2 Define the Agent's Responsibilities

Clearly explain what the agent should and should not do.

### 7.3 Give Tool Usage Rules

Explain the purpose of each available tool and the situations in which it should be used.

### 7.4 Define the Expected Output

Specify whether the agent should return a summary, report, JSON object, list, or another format.

### 7.5 Include Failure Handling

Tell the agent how to respond when a tool fails, information is missing, or a task cannot be completed.

### 7.6 Avoid Conflicting Instructions

Instructions should not contradict each other.

For example, asking an agent to provide detailed explanations while also requiring every response to contain only one sentence can create conflicting requirements.

### 7.7 Test and Improve Prompts

Test prompts with different user requests and evaluate whether the agent behaves as expected.

Improve instructions when you discover inconsistent or incorrect behavior.

## 8. Common Mistakes in System Prompt Design

| Mistake | Why It Is a Problem |
|---|---|
| Vague instructions | The agent may misunderstand its responsibilities. |
| Missing objectives | The agent may not know what result is expected. |
| No tool instructions | The agent may choose tools incorrectly. |
| No output format | Responses may become inconsistent. |
| Conflicting rules | The agent may behave unpredictably. |
| No failure handling | The agent may hide errors or produce unsupported answers. |
| Depending only on prompts for security | Instructions cannot replace actual application-level security controls. |

## 9. System Prompts Are Not Security Mechanisms

System prompts can guide an agent's behavior, but they cannot guarantee security.

For example, an instruction such as:

```text
Never access private user information.
```

does not technically prevent an agent from accessing that information if its application has already granted unrestricted access.

Important security controls should also be implemented outside the prompt:

- Tool permission checks.
- Authentication and authorization.
- Input validation.
- Access restrictions.
- Human approval for sensitive actions.
- Secure handling of API keys and credentials.

**Remember:** Prompts guide model behavior. Application-level controls enforce permissions and security.

## 10. Key Takeaways

- A system prompt defines how an AI model or agent should behave.
- It provides the agent with a role, objective, instructions, and constraints.
- User prompts provide the specific tasks or questions.
- Tool instructions help guide when and how tools should be requested.
- Output instructions help maintain consistent responses.
- Failure-handling instructions help agents respond honestly when something goes wrong.
- System prompts guide behavior but do not guarantee correct results or provide security by themselves.
- Effective prompts should be clear, specific, structured, and tested.

## What's Next?

Now that we understand how system prompts guide AI agents, let's learn how agents interact with external tools.

**Next Topic:** [08. Tool Calling](08-tool-calling.md)
