# CLAUDE.md - AI Assistant Guide for OASIS

**Last Updated**: November 17, 2025
**Version**: 0.2.0
**Purpose**: Guide for AI assistants working with the OASIS codebase

---

## 📖 Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Key Concepts](#key-concepts)
4. [Development Workflow](#development-workflow)
5. [Code Conventions](#code-conventions)
6. [Common Tasks](#common-tasks)
7. [Testing Guidelines](#testing-guidelines)
8. [Architecture Patterns](#architecture-patterns)
9. [Troubleshooting](#troubleshooting)
10. [Resources](#resources)

---

## 🎯 Project Overview

### What is OASIS?

OASIS (Open Agent Social Interaction Simulations) is a **scalable social media simulator** that uses LLM agents to simulate up to 1 million users on platforms like Twitter and Reddit.

### Core Purpose

- **Research Tool**: Study social phenomena (polarization, information spread, herd behavior)
- **Multi-Agent System**: Complex interactions between LLM-powered agents
- **Platform Simulation**: Realistic Twitter and Reddit environments
- **Recommendation Systems**: Interest-based and hot-score algorithms

### Technology Stack

- **Language**: Python 3.10-3.11
- **Agent Framework**: CAMEL-AI (ChatAgent base class)
- **LLM Support**: OpenAI, vLLM, custom backends
- **Database**: SQLite3 with async operations
- **Visualization**: Neo4j for network graphs
- **Package Manager**: Poetry
- **Testing**: pytest with pytest-asyncio
- **License**: Apache 2.0

---

## 📁 Codebase Structure

### Directory Layout

```
oasis/
├── oasis/                      # Main package
│   ├── clock/                  # Simulation time management
│   │   └── clock.py           # Clock class for time magnification
│   ├── environment/           # Simulation environment (PettingZoo-style)
│   │   ├── env.py            # OasisEnv - main simulation class
│   │   ├── env_action.py     # LLMAction, ManualAction
│   │   └── make.py           # Factory: oasis.make()
│   ├── social_agent/         # Agent implementation
│   │   ├── agent.py          # SocialAgent (extends CAMEL ChatAgent)
│   │   ├── agent_graph.py    # AgentGraph - manages agent relationships
│   │   ├── agents_generator.py # generate_twitter/reddit_agent_graph()
│   │   ├── agent_action.py   # SocialAction - available actions
│   │   └── agent_environment.py # SocialEnvironment - agent's view
│   ├── social_platform/      # Platform infrastructure
│   │   ├── platform.py       # Platform class (core logic)
│   │   ├── database.py       # SQLite operations (create, fetch, update)
│   │   ├── recsys.py         # Recommendation algorithms
│   │   ├── channel.py        # Communication channel between agents
│   │   ├── typing.py         # Enums: ActionType, RecsysType, etc.
│   │   ├── platform_utils.py # Utility functions
│   │   └── config/           # Configuration classes
│   │       ├── user.py       # UserInfo class
│   │       └── neo4j.py      # Neo4j configuration
│   └── testing/              # Testing utilities
│       └── show_db.py        # Database inspection tools
├── examples/                  # Usage examples
│   ├── reddit_simulation_openai.py    # Basic Reddit example
│   ├── twitter_simulation_openai.py   # Basic Twitter example
│   ├── custom_platform_simulation.py  # Custom platform
│   ├── custom_prompt_simulation.py    # Custom agent prompts
│   ├── different_model_simulation.py  # Per-agent models
│   ├── twitter_simulation_vllm.py     # vLLM backend
│   ├── search_tools_simulation.py     # Tool integration
│   ├── sympy_tools_simulation.py      # SymPy tools
│   └── experiment/           # Research experiments
│       ├── reddit_emall_demo/         # E-commerce simulation
│       ├── reddit_simulation_align_with_human/  # Human alignment
│       ├── reddit_simulation_counterfactual/    # Counterfactual analysis
│       ├── twitter_simulation_1M_agents/        # 1M agent scale
│       └── twitter_simulation/                  # Various Twitter studies
├── generator/                # User profile generators
│   ├── reddit/              # Reddit user generation
│   │   └── user_generate.py # GPT-based profile creation
│   └── twitter/             # Twitter user generation
│       ├── gen.py           # User generation
│       ├── network.py       # Network structure
│       ├── ba.py            # Barabási–Albert model
│       └── rag.py           # RAG for enhancement
├── visualization/           # Analysis and visualization
│   ├── dynamic_follow_network/        # Neo4j network viz
│   ├── reddit_simulation_align_with_human/  # Score analysis
│   ├── reddit_simulation_counterfactual/    # Counterfactual plots
│   └── twitter_simulation/                  # Twitter analytics
├── test/                    # Test suite
│   ├── agent/              # Agent tests (6 modules)
│   ├── infra/              # Infrastructure tests
│   │   ├── database/       # Database tests (15+ modules)
│   │   └── recsys/         # Recommendation system tests
│   └── conftest.py         # Pytest configuration
├── data/                   # Data files
│   ├── reddit/            # Reddit user profiles
│   ├── twitter_dataset/   # Twitter datasets
│   └── emall/             # E-commerce data
├── docs/                  # Documentation (Mintlify)
│   ├── cookbooks/         # How-to guides
│   ├── essentials/        # Core concepts
│   ├── key_modules/       # Module documentation
│   ├── simulation/        # Simulation guides
│   └── api-reference/     # API docs
└── licenses/              # License files
```

### Key Files to Know

| File | Purpose | When to Modify |
|------|---------|----------------|
| `oasis/__init__.py` | Package exports | Adding new public APIs |
| `oasis/environment/env.py` | Main simulation loop | Changing environment behavior |
| `oasis/social_agent/agent.py` | Agent implementation | Adding agent capabilities |
| `oasis/social_platform/platform.py` | Platform logic | Adding platform features |
| `oasis/social_platform/typing.py` | Type definitions | Adding new action types |
| `oasis/social_platform/database.py` | Database operations | Adding new data models |
| `pyproject.toml` | Dependencies & metadata | Adding dependencies |
| `README.md` | User-facing documentation | Updating examples/features |

---

## 🧠 Key Concepts

### 1. Agent Graph

**What**: Network of agents with relationships (follow, mute)

**Class**: `AgentGraph` in `oasis/social_agent/agent_graph.py`

**Key Methods**:
- `add_agent(agent)` - Add agent to graph
- `get_agent(agent_id)` - Retrieve agent by ID
- `get_agents()` - Get all agents
- `add_relationship(from_id, to_id, rel_type)` - Add edge

**Usage**:
```python
from oasis import generate_reddit_agent_graph

agent_graph = await generate_reddit_agent_graph(
    profile_path="./data/reddit/user_data_36.json",
    model=openai_model,
    available_actions=[ActionType.CREATE_POST, ActionType.LIKE_POST]
)
```

**Performance Note**: Slow at 1M+ agents (see TODO items)

### 2. Social Agent

**What**: LLM-powered agent that can perform social actions

**Class**: `SocialAgent` in `oasis/social_agent/agent.py`

**Extends**: CAMEL-AI's `ChatAgent`

**Key Attributes**:
- `social_agent_id` - Unique identifier
- `user_info` - UserInfo with profile details
- `env` - SocialEnvironment (agent's view of platform)
- `action_tools` - Available actions as function tools

**Configuration Options**:
- Custom system prompts via `user_info_template`
- Custom models (can be different per agent)
- Custom tools (search, computation, etc.)
- Available actions subset

### 3. Actions

**What**: Operations agents can perform on the platform

**Enum**: `ActionType` in `oasis/social_platform/typing.py`

**Categories**:

**Content Actions**:
- `CREATE_POST` - Post content
- `CREATE_COMMENT` - Comment on posts
- `REPOST` - Share existing post
- `QUOTE_POST` - Quote post with comment

**Engagement Actions**:
- `LIKE_POST` / `UNLIKE_POST`
- `DISLIKE_POST` / `UNDO_DISLIKE_POST`
- `LIKE_COMMENT` / `UNLIKE_COMMENT`
- `DISLIKE_COMMENT` / `UNDO_DISLIKE_COMMENT`

**Social Actions**:
- `FOLLOW` / `UNFOLLOW`
- `MUTE` / `UNMUTE`
- `SEARCH_USER`

**Discovery Actions**:
- `REFRESH` - Get recommended posts
- `SEARCH_POSTS` - Search content
- `TREND` - Get trending posts

**Other**:
- `DO_NOTHING` - Skip turn
- `SIGNUP` - Register new user
- `PURCHASE_PRODUCT` - E-commerce (Reddit only)

### 4. Platform

**What**: The social media environment (Twitter or Reddit)

**Class**: `Platform` in `oasis/social_platform/platform.py`

**Key Responsibilities**:
- Database management (SQLite)
- Action execution
- Recommendation system
- Time simulation via Clock
- Channel management

**Platform Types**:
```python
from oasis import DefaultPlatformType

# Option 1: Use default platform
env = oasis.make(
    agent_graph=agent_graph,
    platform=DefaultPlatformType.TWITTER,  # or REDDIT
    database_path="./simulation.db"
)

# Option 2: Custom platform
custom_platform = Platform(
    db_path="./custom.db",
    recsys_type=RecsysType.TWHIN,
    refresh_rec_post_count=5,
    max_rec_post_len=100
)
env = oasis.make(agent_graph=agent_graph, platform=custom_platform)
```

### 5. Environment

**What**: Main simulation orchestrator (PettingZoo-style API)

**Class**: `OasisEnv` in `oasis/environment/env.py`

**Key Methods**:
- `reset()` - Initialize simulation
- `step(actions)` - Execute one simulation step
- `close()` - Clean up resources

**Step Flow**:
```python
# actions is a dict: {agent: Action, ...}
actions = {
    agent1: LLMAction(),  # Agent decides via LLM
    agent2: ManualAction(ActionType.CREATE_POST, {"content": "Hi"})
}
observations, rewards, dones, infos = await env.step(actions)
```

### 6. Recommendation Systems

**What**: Algorithms for suggesting posts to agents

**Module**: `oasis/social_platform/recsys.py`

**Types**:
- `RecsysType.REDDIT` - Reddit hot algorithm (score + time decay)
- `RecsysType.TWHIN` - TwHIN-BERT embedding similarity
- `RecsysType.RANDOM` - Random selection
- `RecsysType.TWITTER` - (Legacy alias for TWHIN)

**Configuration**:
```python
platform = Platform(
    db_path="./sim.db",
    recsys_type=RecsysType.TWHIN,
    refresh_rec_post_count=5,  # Posts per refresh
    max_rec_post_len=100,      # Max posts in rec table
    following_post_count=3,    # Posts from follows
    use_openai_embedding=True  # Use OpenAI instead of local
)
```

### 7. Database Schema

**Storage**: SQLite3

**Main Tables**:
- `users` - User profiles
- `posts` - All posts (tweets/submissions)
- `comments` - Comments on posts
- `follows` - Follow relationships
- `mutes` - Mute relationships
- `likes` - Post likes
- `dislikes` - Post dislikes
- `comment_likes` - Comment likes
- `comment_dislikes` - Comment dislikes
- `traces` - Agent action history
- `rec_table` - Recommendation matrix
- `products` - E-commerce items (Reddit)

**Access**: See `oasis/social_platform/database.py` for all operations

---

## 🛠️ Development Workflow

### Setting Up Development Environment

```bash
# 1. Clone repository
git clone https://github.com/camel-ai/oasis.git
cd oasis

# 2. Create virtual environment (Python 3.10 or 3.11)
python3.11 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install poetry
poetry install

# 4. Set up pre-commit hooks
pre-commit install

# 5. Set environment variables
export OPENAI_API_KEY="your-api-key"
# Optional: NEO4J_URI, NEO4J_USERNAME, NEO4J_PASSWORD for visualization

# 6. Run tests to verify setup
pytest test/
```

### Git Workflow

```bash
# Create feature branch
git checkout -b feature/your-feature-name

# Make changes, commit frequently
git add .
git commit -m "feat: add new recommendation algorithm"

# Follow conventional commits:
# feat: new feature
# fix: bug fix
# docs: documentation
# test: tests
# refactor: code refactoring
# perf: performance improvement

# Push to remote
git push -u origin feature/your-feature-name

# Create pull request on GitHub
```

### Branch Naming Conventions

- `feature/*` - New features
- `fix/*` - Bug fixes
- `docs/*` - Documentation updates
- `refactor/*` - Code refactoring
- `test/*` - Test additions/fixes
- `perf/*` - Performance improvements

---

## 📝 Code Conventions

### Python Style

**Follow PEP 8** with these specifics:

```python
# 1. Imports - organized in groups
# Standard library
import asyncio
import os
from datetime import datetime

# Third-party
from camel.agents import ChatAgent
from camel.models import ModelFactory

# Local
from oasis.social_agent.agent import SocialAgent
from oasis.social_platform.typing import ActionType

# 2. Type hints - always use
def create_agent(
    agent_id: int,
    user_info: UserInfo,
    model: BaseModelBackend | None = None
) -> SocialAgent:
    """Create a social agent.

    Args:
        agent_id: Unique identifier for the agent.
        user_info: User profile information.
        model: Optional model backend. Defaults to GPT-4o-mini.

    Returns:
        Configured SocialAgent instance.
    """
    pass

# 3. Docstrings - Google style with r""" for raw strings
class MyClass:
    r"""Brief description.

    Longer description with details.

    Args:
        param1: Description of param1.
        param2: Description of param2.

    Attributes:
        attr1: Description of attr1.
    """

# 4. Async/await - use consistently
async def perform_action(self) -> dict[str, Any]:
    result = await self.platform.execute_action()
    return result

# 5. Enums - use for constants
class ActionType(Enum):
    CREATE_POST = "create_post"
    LIKE_POST = "like_post"

# 6. Error handling - be specific
try:
    result = await agent.step()
except ValueError as e:
    logger.error(f"Invalid action: {e}")
    raise
except Exception as e:
    logger.exception(f"Unexpected error: {e}")
```

### File Headers

All Python files must include Apache 2.0 license header:

```python
# =========== Copyright 2023 @ CAMEL-AI.org. All Rights Reserved. ===========
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
# =========== Copyright 2023 @ CAMEL-AI.org. All Rights Reserved. ===========
```

### Logging

**Use structured logging**:

```python
import logging

# Module-level logger
logger = logging.getLogger(__name__)
logger.setLevel("INFO")

# File handler with timestamp
from datetime import datetime
now = datetime.now().strftime("%Y-%m-%d_%H-%M-%S")
file_handler = logging.FileHandler(f"./log/module-{now}.log")
file_handler.setFormatter(
    logging.Formatter("%(levelname)s - %(asctime)s - %(name)s - %(message)s")
)
logger.addHandler(file_handler)

# Usage
logger.info(f"Agent {agent_id} performed action {action_type}")
logger.warning(f"Action {action} not in available actions")
logger.error(f"Database error: {error}")
```

**Log levels**:
- `DEBUG` - Detailed diagnostic info
- `INFO` - General informational messages
- `WARNING` - Warning messages (recoverable issues)
- `ERROR` - Error messages (operation failed)

### Configuration Management

**DO**:
```python
import os

# Use environment variables
api_key = os.getenv("OPENAI_API_KEY")
if not api_key:
    raise ValueError("OPENAI_API_KEY environment variable required")
```

**DON'T**:
```python
# Never hardcode API keys
api_key = "sk-xxxxxxxxxxxxx"  # ❌ WRONG
```

### Async Best Practices

```python
# 1. Use semaphore for rate limiting
semaphore = asyncio.Semaphore(128)

async def call_llm(self):
    async with self.llm_semaphore:
        result = await self.model.run()
    return result

# 2. Gather concurrent operations
results = await asyncio.gather(*[
    agent.step() for agent in agents
])

# 3. Handle exceptions in gather
results = await asyncio.gather(
    *tasks,
    return_exceptions=True
)
for result in results:
    if isinstance(result, Exception):
        logger.error(f"Task failed: {result}")
```

---

## 🔧 Common Tasks

### Adding a New Action Type

**Step 1**: Add to `ActionType` enum in `oasis/social_platform/typing.py`

```python
class ActionType(Enum):
    # ... existing actions ...
    NEW_ACTION = "new_action"
```

**Step 2**: Implement action in `oasis/social_platform/database.py`

```python
def perform_new_action(
    cursor: sqlite3.Cursor,
    agent_id: int,
    target_id: int,
    **kwargs
) -> dict[str, Any]:
    """Perform new action.

    Args:
        cursor: Database cursor.
        agent_id: ID of acting agent.
        target_id: Target entity ID.

    Returns:
        Result dictionary.
    """
    # Implementation
    cursor.execute("INSERT INTO ...")
    return {"success": True, "message": "Action performed"}
```

**Step 3**: Add to `SocialAction` in `oasis/social_agent/agent_action.py`

```python
def new_action(self, target_id: int) -> str:
    """Perform new action on target.

    Args:
        target_id: ID of target entity.

    Returns:
        JSON result string.
    """
    result = self.twitter_channel.new_action(
        agent_id=self.agent_id,
        target_id=target_id
    )
    return json.dumps(result)
```

**Step 4**: Add to `Channel` if needed in `oasis/social_platform/channel.py`

**Step 5**: Add tests in `test/infra/database/test_new_action.py`

**Step 6**: Update documentation in `docs/`

### Adding a New Platform

**Step 1**: Create platform configuration

```python
# In environment/make.py or custom code
custom_platform = Platform(
    db_path="./my_platform.db",
    channel=Channel(),
    recsys_type=RecsysType.CUSTOM,
    # Platform-specific parameters
    show_score=True,
    allow_self_rating=False,
    refresh_rec_post_count=10,
    max_rec_post_len=50
)
```

**Step 2**: Create custom agent generator (optional)

```python
async def generate_custom_platform_agents(
    profile_path: str,
    model: BaseModelBackend,
    available_actions: list[ActionType]
) -> AgentGraph:
    # Load profiles
    # Create agents
    # Build agent graph
    return agent_graph
```

**Step 3**: Add custom recommendation system if needed

```python
# In oasis/social_platform/recsys.py
def rec_sys_custom(
    cursor: sqlite3.Cursor,
    agent_id: int,
    **kwargs
) -> list[int]:
    """Custom recommendation algorithm."""
    # Implementation
    return post_ids
```

### Adding Custom Agent Tools

**Example**: Add Wikipedia search tool

```python
from camel.toolkits import FunctionTool

def search_wikipedia(query: str) -> str:
    """Search Wikipedia for information.

    Args:
        query: Search query.

    Returns:
        Wikipedia summary.
    """
    # Implementation
    return summary

# Create agent with custom tool
agent = SocialAgent(
    agent_id=0,
    user_info=user_info,
    model=model,
    available_actions=[ActionType.CREATE_POST],
    tools=[FunctionTool(search_wikipedia)]
)
```

### Customizing Agent Prompts

**Method 1**: Custom system message template

```python
from camel.prompts import TextPrompt

custom_template = TextPrompt(
    """You are a social media user with the following profile:
    Name: {name}
    Bio: {bio}
    Interests: {interests}

    Your goal is to {goal}.
    You should {behavior_instruction}.
    """
)

agent = SocialAgent(
    agent_id=0,
    user_info=user_info,
    user_info_template=custom_template,
    model=model
)
```

**Method 2**: Modify `UserInfo.to_custom_system_message()`

### Running Large-Scale Simulations

**Best Practices for 100k+ agents**:

```python
# 1. Use high semaphore limit for parallelism
env = OasisEnv(
    agent_graph=agent_graph,
    platform=platform,
    semaphore=512  # Higher for more parallelism
)

# 2. Use active threshold (not all agents act each step)
# In agents_generator.py, uncomment active threshold logic
# Agents act with probability based on activity level

# 3. Optimize database operations
# Use batch inserts where possible
# Add indexes for frequently queried columns

# 4. Use vLLM for faster inference
from camel.models import ModelFactory
from camel.types import ModelPlatformType

model = ModelFactory.create(
    model_platform=ModelPlatformType.VLLM,
    # vLLM configuration
)

# 5. Monitor memory usage
import psutil
process = psutil.Process()
print(f"Memory: {process.memory_info().rss / 1024**3:.2f} GB")
```

### Debugging Simulations

```python
# 1. Enable detailed logging
import logging
logging.basicConfig(level=logging.DEBUG)

# 2. Use database inspection
from oasis import print_db_contents
print_db_contents("./simulation.db")

# 3. Check agent history
cursor.execute("""
    SELECT * FROM traces
    WHERE agent_id = ?
    ORDER BY timestamp DESC
    LIMIT 10
""", (agent_id,))

# 4. Inspect recommendation table
from oasis.social_platform.database import fetch_rec_table_as_matrix
rec_matrix = fetch_rec_table_as_matrix(cursor)
print(rec_matrix)

# 5. Use IPython for interactive debugging
import IPython; IPython.embed()
```

---

## 🧪 Testing Guidelines

### Test Structure

```
test/
├── conftest.py              # Shared fixtures
├── agent/                   # Agent tests
│   ├── test_agent.py
│   ├── test_agent_graph.py
│   ├── test_agent_tools.py
│   └── ...
└── infra/                   # Infrastructure tests
    ├── database/            # Database operation tests
    │   ├── test_user.py
    │   ├── test_post.py
    │   └── ...
    └── recsys/              # Recommendation tests
```

### Writing Tests

```python
# test/agent/test_my_feature.py
import pytest
from oasis import SocialAgent, UserInfo

@pytest.mark.asyncio
async def test_agent_creation():
    """Test that agents are created correctly."""
    user_info = UserInfo(
        name="Test User",
        bio="Test bio",
        # ... other fields
    )

    agent = SocialAgent(
        agent_id=0,
        user_info=user_info
    )

    assert agent.social_agent_id == 0
    assert agent.user_info.name == "Test User"

@pytest.fixture
async def sample_env():
    """Fixture providing a test environment."""
    # Setup
    env = create_test_environment()
    yield env
    # Teardown
    await env.close()

@pytest.mark.asyncio
async def test_action_execution(sample_env):
    """Test action execution in environment."""
    actions = {agent: ManualAction(...)}
    result = await sample_env.step(actions)
    assert result is not None
```

### Running Tests

```bash
# Run all tests
pytest

# Run specific test file
pytest test/agent/test_agent.py

# Run with coverage
pytest --cov=oasis --cov-report=html

# Run specific test
pytest test/agent/test_agent.py::test_agent_creation

# Run with verbose output
pytest -v

# Run async tests only
pytest -m asyncio

# Run and show print statements
pytest -s
```

### Test Fixtures

Common fixtures in `conftest.py`:

```python
@pytest.fixture
def temp_db():
    """Temporary database for testing."""
    db_path = "./test_temp.db"
    yield db_path
    if os.path.exists(db_path):
        os.remove(db_path)

@pytest.fixture
async def sample_agent():
    """Sample agent for testing."""
    # Create and return agent
    pass
```

### Known Test Issues

**Current Issues** (as of Nov 2025):
- Import errors in 25 test modules
- Some tests require external services (Neo4j, OpenAI API)
- Tests may need environment variables set

**Workaround**:
```bash
# Set required environment variables
export OPENAI_API_KEY="test-key"
export NEO4J_URI="bolt://localhost:7687"

# Run only working tests
pytest test/infra/database/test_create_fetch_database.py
```

---

## 🏗️ Architecture Patterns

### 1. Async-First Design

**Pattern**: All I/O operations are async

```python
# Environment
async def reset(self) -> None
async def step(self, actions) -> tuple
async def close(self) -> None

# Platform operations
async def execute_action(...)
async def get_recommendations(...)

# Agent operations
async def step(self) -> ActionResult
```

**Rationale**: Enables concurrent LLM calls, database ops, and scales to thousands of agents

### 2. Separation of Concerns

**Layers**:

```
┌─────────────────────────────────────┐
│   Environment (OasisEnv)            │  Orchestration
├─────────────────────────────────────┤
│   Agent Graph (AgentGraph)          │  Agent Management
├─────────────────────────────────────┤
│   Social Agent (SocialAgent)        │  Agent Logic
├─────────────────────────────────────┤
│   Platform (Platform)               │  Platform Logic
├─────────────────────────────────────┤
│   Database (SQLite)                 │  Persistence
└─────────────────────────────────────┘
```

**Each layer has clear responsibilities**:
- Environment: Simulation loop, agent coordination
- AgentGraph: Relationship management
- SocialAgent: LLM-based decision making
- Platform: Action execution, recommendations
- Database: Data persistence

### 3. Factory Pattern

**Usage**: Creating agents and environments

```python
# Agent creation
agent_graph = await generate_reddit_agent_graph(
    profile_path="...",
    model=model,
    available_actions=[...]
)

# Environment creation
env = oasis.make(
    agent_graph=agent_graph,
    platform=DefaultPlatformType.REDDIT,
    database_path="..."
)
```

**Benefits**: Encapsulates complex initialization logic

### 4. Channel Pattern

**Pattern**: Communication between agents and platform via Channel

```python
class Channel:
    def create_post(self, agent_id, content):
        return self.platform.create_post(...)

    def like_post(self, agent_id, post_id):
        return self.platform.like_post(...)
```

**Benefits**:
- Decouples agents from platform implementation
- Allows monitoring/logging of all actions
- Enables testing with mock channels

### 5. Action Pattern

**Pattern**: Actions as data objects

```python
# LLM-decided action
LLMAction()

# Programmatic action
ManualAction(
    action_type=ActionType.CREATE_POST,
    action_args={"content": "Hello!"}
)
```

**Benefits**:
- Separates action decision from execution
- Supports both autonomous and scripted agents
- Easy to serialize/replay

### 6. Recommendation Strategy Pattern

**Pattern**: Pluggable recommendation algorithms

```python
class Platform:
    def __init__(self, recsys_type: RecsysType, ...):
        self.recsys_type = recsys_type

    def recommend(self, agent_id):
        if self.recsys_type == RecsysType.REDDIT:
            return rec_sys_reddit(...)
        elif self.recsys_type == RecsysType.TWHIN:
            return rec_sys_personalized_twh(...)
```

**Benefits**: Easy to add new algorithms without changing core code

---

## 🔍 Troubleshooting

### Common Issues

#### 1. Import Errors

**Symptom**: `ImportError: cannot import name 'X'`

**Solutions**:
```bash
# Reinstall package in development mode
pip install -e .

# Check Python version (must be 3.10 or 3.11)
python --version

# Clear Python cache
find . -type d -name __pycache__ -exec rm -rf {} +
find . -type f -name "*.pyc" -delete
```

#### 2. Database Locked

**Symptom**: `sqlite3.OperationalError: database is locked`

**Solutions**:
```python
# Use connection in single thread
# Or disable synchronous mode
db.execute("PRAGMA synchronous = OFF")
db.execute("PRAGMA journal_mode = WAL")
```

#### 3. Out of Memory (Large Simulations)

**Symptom**: Process killed, memory error

**Solutions**:
```python
# 1. Use active threshold (not all agents act each step)
# 2. Reduce semaphore limit
semaphore = 64  # Lower = less memory

# 3. Batch agent processing
for batch in chunks(agents, batch_size=1000):
    await process_batch(batch)

# 4. Clear agent memory periodically
for agent in agents:
    agent.clear_memory()
```

#### 4. API Rate Limits

**Symptom**: OpenAI rate limit errors

**Solutions**:
```python
# Use semaphore to limit concurrent requests
semaphore = 32  # Lower limit

# Use exponential backoff (built into CAMEL)
# Or use local models (vLLM)
```

#### 5. Test Collection Errors

**Symptom**: 25 errors when collecting tests

**Known Issue**: Import dependencies in test modules

**Temporary Workaround**:
```bash
# Run only database tests
pytest test/infra/database/test_create_fetch_database.py

# Or skip problematic tests
pytest --ignore=test/agent/
```

#### 6. Missing Environment Variables

**Symptom**: `ValueError: OPENAI_API_KEY environment variable required`

**Solution**:
```bash
# Set required variables
export OPENAI_API_KEY="sk-..."
export NEO4J_URI="bolt://localhost:7687"  # If using Neo4j
export NEO4J_USERNAME="neo4j"
export NEO4J_PASSWORD="password"
```

### Debugging Strategies

#### Enable Verbose Logging

```python
import logging
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
```

#### Inspect Database

```python
from oasis import print_db_contents
print_db_contents("./simulation.db")

# Or use SQL directly
import sqlite3
conn = sqlite3.connect("./simulation.db")
cursor = conn.cursor()
cursor.execute("SELECT * FROM posts LIMIT 10")
print(cursor.fetchall())
```

#### Profile Performance

```python
import cProfile
import pstats

profiler = cProfile.Profile()
profiler.enable()

# Your code here
await env.step(actions)

profiler.disable()
stats = pstats.Stats(profiler)
stats.sort_stats('cumulative')
stats.print_stats(20)
```

#### Memory Profiling

```python
from memory_profiler import profile

@profile
async def run_simulation():
    # Simulation code
    pass
```

---

## 📚 Resources

### Documentation

- **Official Docs**: https://docs.oasis.camel-ai.org/
- **API Reference**: https://docs.oasis.camel-ai.org/api-reference
- **Paper**: https://arxiv.org/abs/2411.11581
- **CAMEL-AI Docs**: https://www.camel-ai.org/

### Code References

- **Examples Directory**: `examples/` - Working code samples
- **Test Directory**: `test/` - Test examples show usage patterns
- **Visualization**: `visualization/` - Analysis examples

### External Resources

- **CAMEL-AI GitHub**: https://github.com/camel-ai/camel
- **CAMEL Contributing**: https://github.com/camel-ai/camel/blob/master/CONTRIBUTING.md
- **PettingZoo**: https://pettingzoo.farama.org/ (API inspiration)

### Community

- **Discord**: https://discord.camel-ai.org/
- **GitHub Issues**: https://github.com/camel-ai/oasis/issues
- **Reddit**: https://www.reddit.com/r/CamelAI/
- **X (Twitter)**: https://x.com/CamelAIOrg

### Key Dependencies

- **CAMEL-AI** (0.2.43): Agent framework
  - Docs: https://www.camel-ai.org/
  - GitHub: https://github.com/camel-ai/camel
- **sentence-transformers** (3.0.0): Embeddings for recommendations
- **neo4j** (5.23.0): Graph database for network visualization
- **pandas** (2.2.2): Data manipulation
- **pytest-asyncio** (0.23.6): Async test support

---

## 🎓 Learning Path for New Contributors

### Phase 1: Understanding (Week 1)

1. **Read README.md** - Understand project purpose
2. **Run Quick Start** - Get hands-on experience
3. **Read this CLAUDE.md** - Understand architecture
4. **Explore examples/** - See usage patterns
5. **Read UPDATES.md** - Understand current state

### Phase 2: Exploration (Week 2)

1. **Run tests** - See what works
2. **Inspect database** - Understand data model
3. **Read core classes**:
   - `oasis/environment/env.py`
   - `oasis/social_agent/agent.py`
   - `oasis/social_platform/platform.py`
4. **Modify an example** - Make small changes
5. **Check visualization** - Run analysis scripts

### Phase 3: Contribution (Week 3+)

1. **Pick an issue** from GitHub
2. **Create branch** following conventions
3. **Make changes** following code conventions
4. **Write tests** for your changes
5. **Submit PR** with clear description

---

## 📞 Getting Help

### For AI Assistants

When helping users with OASIS:

1. **Check this file first** for architecture and conventions
2. **Refer to examples/** for working code patterns
3. **Check UPDATES.md** for known issues and current state
4. **Look at tests/** for usage examples
5. **Check TODO comments** in code for known limitations

### For Humans

1. **Documentation**: Start with docs.oasis.camel-ai.org
2. **Examples**: Check examples/ directory
3. **Discord**: Ask in #oasis channel
4. **GitHub Issues**: Search existing issues first
5. **Email**: camel.ai.team@gmail.com for research collaborations

---

## 📄 License

This project is licensed under the Apache License 2.0.

All contributions must include the license header in new files.

See `LICENSE` file for details.

---

**Last Updated**: November 17, 2025
**Maintained By**: CAMEL-AI.org
**Version**: 0.2.0

*This document is a living guide. Update it when making significant changes to architecture, conventions, or workflows.*
