# 🔬 Deep Research Agent System

A comprehensive multi-agent research system built from scratch using LangGraph. This project demonstrates how to create sophisticated AI research agents that can cl## 🔧 Technical Implementation

### State Management
The system uses sophisticated state management with different schemas for different components:

```python
# Input validation
AgentInputState: Only accepts user messages

# Full workflow state
AgentState: Complete system state with all fields

# Research-specific state
ResearcherState: Individual agent working state

# Supervisor coordination state
SupervisorState: Multi-agent coordination state
```

### Async Patterns
Strategic use of async patterns for performance:
- **Parallel Research**: Multiple agents working simultaneously
- **Tool Execution**: Concurrent web searches and API calls
- **State Transitions**: Efficient graph traversal

### LangGraph Features
Advanced graph patterns implemented:
- **Conditional Routing**: Dynamic path selection based on state
- **Subgraph Composition**: Modular agent architectures
- **Command System**: Explicit state updates and flow control
- **Structured Outputs**: Reliable decision making with Pydantic

## 🚀 What I Learned

### Multi-Agent Patterns
- **Supervisor Pattern**: Coordinating multiple worker agents
- **ReAct Loops**: Reason-Act-Observe cycles for iterative research
- **Context Isolation**: Separate state spaces for different agents

### System Integration
- **Subgraph Composition**: Building complex systems from modular components  
- **State Flow Design**: Managing data transitions across system boundaries
- **Protocol Integration**: Working with MCP servers and external APIs

### Production Considerations
- **Error Handling**: Graceful failure recovery
- **Resource Management**: Controlling API usage and iteration limits
- **Performance Optimization**: Async patterns for concurrent operations

## 📊 Example Results

The system can handle complex research queries like:

**Input**: "Compare OpenAI vs Anthropic approaches to AI safety"

**Output**: Comprehensive report with:
- Detailed analysis of each company's safety approaches
- Comparative insights and methodologies
- Specific citations and sources
- Well-structured sections and conclusions

## 🎓 Learning Journey

This project demonstrates progression through:quirements, conduct parallel research, and generate detailed reports.

## 🎯 What I Built

This repository contains a complete implementation of a deep research system that can:

- **Clarify Research Scope**: Intelligently determine if user queries need clarification
- **Conduct Multi-Agent Research**: Deploy parallel research agents for complex topics
- **Integrate Multiple Data Sources**: Use both web search APIs and Model Context Protocol (MCP) servers
- **Generate Comprehensive Reports**: Synthesize findings into detailed, well-structured reports

## 🏗️ System Architecture

```mermaid
graph TD
    A[User Input] --> B[Scoping Agent]
    B --> C{Needs Clarification?}
    C -->|Yes| D[Clarify with User]
    C -->|No| E[Generate Research Brief]
    D --> E
    E --> F[Supervisor Agent]
    F --> G[Research Agent 1]
    F --> H[Research Agent 2]
    F --> I[Research Agent N]
    G --> J[Aggregate Results]
    H --> J
    I --> J
    J --> K[Generate Final Report]
    K --> L[Comprehensive Research Report]
    
    style A fill:#e1f5fe
    style L fill:#c8e6c9
    style F fill:#fff3e0
    style G fill:#fce4ec
    style H fill:#fce4ec
    style I fill:#fce4ec
```

![overview](https://github.com/user-attachments/assets/b71727bd-0094-40c4-af5e-87cdb02123b4)

## � Project Structure

The system is organized into progressive learning modules:

```
deep_research_from_scratch/
├── notebooks/                    # Learning modules (source of truth)
│   ├── 1_scoping.ipynb          # User clarification & brief generation
│   ├── 2_research_agent.ipynb   # Basic research agent with web search
│   ├── 3_research_agent_mcp.ipynb # Advanced agent with MCP integration
│   ├── 4_research_supervisor.ipynb # Multi-agent coordination
│   ├── 5_full_agent.ipynb       # Complete end-to-end system
│   └── utils.py                 # Shared utilities
├── src/deep_research_from_scratch/ # Generated code (auto-created)
│   ├── research_agent.py
│   ├── multi_agent_supervisor.py
│   ├── state_*.py
│   └── prompts.py
└── README.md
```

## 🧩 Key Components

### 1. Scoping Agent
**Purpose**: Transforms user queries into structured research briefs

```mermaid
flowchart LR
    A[User Query] --> B[Clarification Check]
    B --> C{Needs More Info?}
    C -->|Yes| D[Ask Clarifying Questions]
    C -->|No| E[Generate Research Brief]
    D --> E
    E --> F[Structured Research Plan]
    
    style A fill:#e3f2fd
    style F fill:#e8f5e8
```

**Features**:
- Intelligent clarification detection using structured outputs
- Conversion of conversations into detailed research questions
- Date-aware context for timely research

### 2. Research Agent
**Purpose**: Conducts iterative research with web search and analysis

```mermaid
stateDiagram-v2
    [*] --> Analyze
    Analyze --> Search: Need more info
    Search --> Think: Process results
    Think --> Search: Continue research
    Think --> Compress: Research complete
    Compress --> [*]
    
    note right of Search: Web search via Tavily API
    note right of Think: Strategic reflection
    note right of Compress: Synthesize findings
```

**Features**:
- Iterative search and analysis cycles
- Strategic reflection to guide research direction
- Automatic research compression for context management
- Integration with external APIs (Tavily search)

### 3. MCP Integration Agent
**Purpose**: Enhanced research using Model Context Protocol servers

**Features**:
- Local file system access for document research
- Secure directory permissions
- Async operations for better performance
- Protocol-agnostic tool integration

### 4. Supervisor Agent
**Purpose**: Coordinates multiple research agents for complex queries

```mermaid
graph TD
    A[Research Brief] --> B[Supervisor Analysis]
    B --> C{Research Strategy}
    C -->|Simple| D[Single Agent]
    C -->|Complex| E[Parallel Agents]
    E --> F[Agent 1: Topic A]
    E --> G[Agent 2: Topic B]
    E --> H[Agent 3: Topic C]
    F --> I[Aggregate Results]
    G --> I
    H --> I
    D --> I
    I --> J[Synthesized Findings]
    
    style A fill:#e1f5fe
    style J fill:#c8e6c9
    style E fill:#fff3e0
```

**Features**:
- Dynamic agent deployment based on research complexity
- Parallel execution using async/await patterns
- Intelligent task decomposition
- Result aggregation and synthesis

### 5. Full System Integration
**Purpose**: Complete end-to-end research workflow

**Three-Phase Architecture**:
1. **Scope**: Clarify user intent and generate research brief
2. **Research**: Execute multi-agent research coordination
3. **Write**: Synthesize findings into comprehensive reports

## 🚀 Setup & Usage

- Python 3.11+
- OpenAI API key
- Tavily API key (for web search)

### Installation
```bash
# Clone the repository
git clone <your-repo-url>
cd deep_research_from_scratch

# Install dependencies
pip install -e .

# Set up environment variables
export OPENAI_API_KEY="your-key-here"
export TAVILY_API_KEY="your-key-here"
```

### Running the System
```python
from deep_research_from_scratch.research_agent_full import deep_researcher

# Simple research query
result = deep_researcher.invoke({
    "messages": [{"role": "user", "content": "Research the latest trends in AI safety"}]
})

print(result["final_report"])
```

### Development Workflow
This project uses a unique notebook-driven development approach:

1. **Edit notebooks** in `notebooks/` directory
2. **Run cells** to regenerate source code
3. **Test changes** by running subsequent notebook cells
4. **Source files** in `src/` are automatically updated

> ⚠️ **Important**: Only modify notebooks! The Python files in `src/` are auto-generated.

## Background 

Research is an open‑ended task; the best strategy to answer a user request can’t be easily known in advance. Requests can require different research strategies and varying levels of search depth. Consider this request. 

[Agents](https://langchain-ai.github.io/langgraph/tutorials/workflows/#agent) are well suited to research because they can flexibly apply different strategies, using intermediate results to guide their exploration. Open deep research uses an agent to conduct research as part of a three step process:

1. **Scope** – clarify research scope
2. **Research** – perform research
3. **Write** – produce the final report

## 📝 Organization 

This repo contains 5 tutorial notebooks that build a deep research system from scratch:

1. **Basic Agents**: Simple ReAct loops with web search
2. **Advanced Integration**: MCP servers and protocol handling
3. **Multi-Agent Systems**: Parallel coordination and supervision
4. **Production Systems**: End-to-end workflows with proper state management

Each notebook builds on previous concepts, culminating in a production-ready research system capable of handling complex, multi-faceted queries.

## 📚 Learning Modules

### 1. Scoping Agent (`notebooks/1_scoping.ipynb`)
- **Focus**: User clarification and research brief generation
- **Key Skills**: Structured outputs, conditional routing, state management
- **Implementation**: Two-step workflow with intelligent clarification detection

### 2. Basic Research Agent (`notebooks/2_research_agent.ipynb`)
- **Focus**: Iterative research with web search integration
- **Key Skills**: ReAct patterns, tool integration, search optimization
- **Implementation**: Synchronous tool execution with content summarization

### 3. MCP Integration (`notebooks/3_research_agent_mcp.ipynb`)
- **Focus**: Model Context Protocol server integration
- **Key Skills**: Protocol-based tool access, async operations
- **Implementation**: Local file system access with secure permissions

### 4. Multi-Agent Supervisor (`notebooks/4_research_supervisor.ipynb`)
- **Focus**: Parallel research coordination
- **Key Skills**: Supervisor patterns, async orchestration, task delegation
- **Implementation**: Dynamic agent deployment with parallel execution

### 5. Complete System (`notebooks/5_full_agent.ipynb`)
- **Focus**: End-to-end integration of all components
- **Key Skills**: System architecture, subgraph composition
- **Implementation**: Three-phase workflow with comprehensive state management

## 🤝 Contributing

This is a learning project, but suggestions and improvements are welcome! Feel free to:
- Open issues for questions or bugs
- Submit pull requests for enhancements
- Share your own implementations and variations

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

Built as part of learning LangGraph and multi-agent systems. This project showcases practical implementation of advanced AI agent patterns, demonstrating both the technical depth and architectural considerations needed for production multi-agent systems.

The project follows a unique notebook-driven development approach where Jupyter notebooks serve as the source of truth, automatically generating the corresponding Python package structure through `%%writefile` magic commands.

---

*This project demonstrates the progression from simple agent patterns to sophisticated multi-agent research systems, providing a comprehensive learning resource for AI agent development.* 
