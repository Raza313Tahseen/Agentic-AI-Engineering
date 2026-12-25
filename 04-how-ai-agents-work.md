# 04. How AI Agents Work

## 1. Introduction

AI agents work by receiving information, understanding a goal, making decisions, performing actions, and observing the results.

Unlike a basic AI application that generates a response to a single input, an AI agent can follow a multi-step process to complete a task.

For example:

Imagine asking an AI agent:

"Find information about the latest AI technologies and prepare a report."

The agent may:

1. Understand the user's request.
2. Identify the required research tasks.
3. Create a plan.
4. Select appropriate tools.
5. Search for relevant information.
6. Analyze the results.
7. Decide whether more information is required.
8. Generate the final report.

This process allows an AI agent to work towards completing a complex objective.

## 2. Basic Working Architecture of an AI Agent

A modern LLM-based AI agent generally contains the following components:

- **Input:** Receives the user's request.
- **LLM:** Understands instructions and helps make decisions.
- **Planning:** Determines the steps required to complete a task.
- **Tools:** Performs external operations.
- **Memory:** Stores and retrieves relevant information.
- **Observation:** Examines the results of executed actions.
- **Output:** Returns the final result.

### Basic Architecture

```text
             User Input
                 |
                 v
             AI Agent
                 |
                 v
          Input Processing
                 |
                 v
                LLM
                 |
                 v
         Planning and Reasoning
                 |
                 v
            Tool Selection
                 |
                 v
          Tool Execution
                 |
                 v
             Observation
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

The agent may repeat the reasoning and action process several times until the task is completed or it reaches a stopping condition.

## 3. Step-by-Step Working Process

Let's understand each stage using an AI research agent as an example.

**User request:**

"Research the benefits of Generative AI in healthcare and prepare a report."

### Step 1: Input and Goal Understanding

The agent receives the user's request and identifies the main objective.

It needs to understand:

- What information is required?
- What is the subject?
- What should the final output contain?

In this example, the goal is to research the applications and benefits of Generative AI in healthcare.

### Step 2: Planning

After understanding the objective, the agent determines the steps required to complete it.

A possible plan could be:

1. Research Generative AI applications in healthcare.
2. Find examples of medical applications.
3. Identify important benefits.
4. Collect supporting information.
5. Organize the findings.
6. Prepare a report.

Planning helps divide a complex task into smaller operations.

### Step 3: Reasoning and Decision Making

The agent determines which action should be performed next.

For example:

- Should it search the internet?
- Should it query a database?
- Does it need additional information?
- Are the available results sufficient?

The LLM can help evaluate the available information and select the next action.

### Step 4: Tool Selection

If external information is required, the agent selects an appropriate tool.

Common tools include:

- Web search tools
- Calculator
- Python interpreter
- Database query tools
- External APIs
- File readers

For our research agent, a web search tool would be useful.

### Step 5: Action Execution

The agent executes the selected tool.

For example, it sends a search query to a search API and receives relevant information.

The tool performs the actual operation, while the agent manages the overall workflow.

### Step 6: Observation

After executing an action, the agent receives the result.

It examines the returned information to determine whether it is useful and relevant.

For example:

- Did the search return relevant information?
- Were any sources missing?
- Is more research required?

### Step 7: Feedback and Iteration

If the available information is insufficient, the agent can decide to perform additional actions.

For example:

1. Search for healthcare applications.
2. Examine the results.
3. Identify missing information about medical imaging.
4. Perform another search.
5. Combine the findings.

This repeated process is commonly called an agent loop.

### Step 8: Final Output

Once the objective is achieved, the agent prepares the final result.

The output might include:

- Introduction
- Applications of Generative AI in healthcare
- Major benefits
- Practical examples
- Challenges
- Conclusion

The agent then returns the completed report to the user.

## 4. Understanding the Agent Loop

One of the most important concepts in Agentic AI is the **Agent Loop**.

An agent loop is a repeated process in which an agent reasons, selects an action, executes it, observes the result, and decides what to do next.

The loop continues until a stopping condition is reached.

### Agent Loop Architecture

```text
          Start
            |
            v
       Receive Input
            |
            v
       LLM Reasoning
            |
            v
      Select an Action
            |
            v
      Execute the Action
            |
            v
       Observe Result
            |
            v
      Is Task Complete?
          /       \
        No         Yes
        |           |
        v           v
    LLM Again    Final Output
```

### Example

Consider an AI agent that performs mathematical calculations.

**User:** Calculate the total cost of 5 products if each costs ₹200.

The agent can:

1. Understand the calculation request.
2. Identify that multiplication is required.
3. Select a calculator tool.
4. Execute `5 × 200`.
5. Observe the result.
6. Return ₹1,000.

Not every task requires a tool. The agent may directly solve simple problems using its model.

## 5. Role of LLM in the Agent Workflow

The LLM is commonly responsible for understanding instructions and helping the agent decide what to do next.

Its responsibilities may include:

- Understanding user requests.
- Interpreting tool descriptions.
- Selecting appropriate tools.
- Generating search queries.
- Analyzing tool results.
- Determining whether the task is complete.
- Preparing final responses.

However, the LLM does not necessarily execute external operations itself.

The surrounding agent framework or application manages tool execution, state, and workflow control.

## 6. Role of Tools in Agent Execution

Tools allow agents to interact with external systems.

For example, an AI data analysis agent might use:

| Tool | Purpose |
|---|---|
| Python | Perform calculations and data analysis |
| Pandas | Process datasets |
| SQL | Retrieve database records |
| Web Search | Retrieve online information |
| File Reader | Read documents |
| API | Communicate with external applications |

The agent decides when a tool is needed, while the application executes the corresponding operation.

## 7. Role of Memory in Agent Workflows

Memory helps an agent maintain useful information during task execution and across interactions.

Two common categories are:

### Short-Term Memory

Stores information needed during the current conversation or task.

Example:

An agent remembers the user's research topic and previously collected search results while preparing a report.

### Long-Term Memory

Stores information that may be useful in future interactions.

Example:

A personal assistant remembers a user's preferred report format for future tasks.

Memory implementation can involve conversation history, databases, or vector stores.

## 8. Types of Agent Execution

AI agents can execute tasks using different approaches.

### 8.1 Single-Step Execution

The agent performs one operation and returns a result.

Example: Using a calculator to multiply two numbers.

### 8.2 Multi-Step Execution

The agent performs multiple operations in sequence.

Example: Searching for information, analyzing results, and preparing a report.

### 8.3 Iterative Execution

The agent repeatedly performs actions based on previous observations.

Example: Searching for additional information when the initial results are insufficient.

These approaches can be combined in more complex agentic workflows.

## 9. Advantages of the Agent Workflow

- **Task Automation:** Performs multiple operations towards a goal.
- **Flexibility:** Can select different actions based on the situation.
- **Tool Integration:** Interacts with external applications and services.
- **Feedback-Based Execution:** Uses observations to determine the next step.
- **Complex Task Handling:** Breaks large objectives into smaller operations.

## 10. Challenges in Agent Execution

- **Incorrect Planning:** The agent may create an ineffective plan.
- **Tool Failures:** External APIs and tools may return errors.
- **Infinite Loops:** Poor stopping conditions may cause repeated execution.
- **Hallucinations:** The LLM may generate incorrect information.
- **High Costs:** Repeated model calls increase resource consumption.
- **Security:** Unrestricted tool access can create risks.

To improve reliability, developers use execution limits, validation, error handling, tool permissions, and human approval where necessary.

## 11. Summary

AI agents work through a sequence of operations that includes understanding goals, planning, reasoning, selecting tools, executing actions, observing results, and producing final outputs.

The agent loop allows a system to repeat these operations when additional actions are required.

Understanding this working process provides the foundation for learning agent architecture, workflows, tool calling, memory, and multi-agent systems.

## 12. What's Next?

In the next topic, we will learn:

**[05. Agent Architecture](05-agent-architecture.md)**

We will explore the structural design of AI agents, understand how their components connect, and examine different architectural approaches used to build intelligent agent systems.
