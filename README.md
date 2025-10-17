# AI Employee - Autonomous Agent

A self-building autonomous AI agent with memory, tool capabilities, and task management.

## Project Structure

```
ai_employee/
├── agent.py              # Main AIAgent class with core functionality
├── requirements.txt      # Python dependencies
├── .env.example         # Example environment configuration
└── README.md            # This file
```

## Setup

1. **Install dependencies:**
   ```bash
   uv run pip install -r requirements.txt
   ```

2. **Configure environment:**
   ```bash
   cp .env.example .env
   # Edit .env with your actual API keys and configuration
   ```

3. **Run the agent:**
   ```bash
   uv run python agent.py
   ```

## Components

### AIAgent Class
The main agent class with the following components:

- **Configuration**: Loads API keys and database DSN from environment variables
- **Memory Storage**: Placeholder for conversation history, task outcomes, and insights
- **Tool Interfaces**: Placeholder for web browsing, code execution, file operations
- **Task Manager**: Placeholder for task breakdown, priority queue, and progress tracking

### System Prompt
The agent uses a concise system prompt that emphasizes:
- Direct, concise responses
- No hallucination
- Tool and memory usage
- Task breakdown
- Learning from past interactions

## Usage

```python
from agent import AIAgent

# Initialize the agent
agent = AIAgent()

# Run with an objective
agent.run("Your objective here")
```

## Next Steps

- [ ] Implement OpenAI API integration
- [ ] Connect memory storage to PostgreSQL database
- [ ] Build tool interfaces (web browsing, code execution)
- [ ] Create task breakdown and management logic
- [ ] Add conversation loop and response handling

