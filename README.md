# Date-Time MCP Server

A reusable **Date-Time Model Context Protocol (MCP) server** that gives AI assistants and applications reliable access to date, time, timezone, and calendar calculations.

Built using Python 3.13 and FastMCP, the server exposes structured date-time operations as MCP tools. It can be used locally through STDIO, connected to supported MCP clients, or deployed as a remote HTTP MCP service.

The project is designed to be reusable across AI agents, scheduling systems, automation workflows, and applications that need accurate date-time operations.

## Table of Contents

- [Features](#-features)
- [Architecture](#-architecture)
- [Available MCP Tools](#-available-mcp-tools)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Configuration](#-configuration)
- [Integration Guide](#-integration-guide)
  - [1. Clone and Run Locally](#1-clone-and-run-locally)
  - [2. Claude Desktop](#2-claude-desktop)
  - [3. OpenAI Codex](#3-openai-codex)
  - [4. Custom AI Agent](#4-custom-ai-agent)
- [Local STDIO vs Remote HTTP](#-local-stdio-vs-remote-http)
- [Using the Tools](#-using-the-tools)
- [Testing](#-testing)
- [Continuous Integration](#-continuous-integration)
- [Error Handling](#-error-handling)
- [Security](#-security)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ Features

### Date and Time
- Retrieve the current date, time, weekday, timezone, and UTC offset.
- Retrieve current date and current time independently.
- Perform timezone-aware date-time operations.
- Retrieve timezone information, including UTC offset and daylight-saving status.

### Date Calculations
- Calculate past and future dates using days, weeks, months, and years.
- Calculate relative date-times using seconds, minutes, hours, days, and weeks.
- Retrieve previous and upcoming dates.
- Retrieve all seven dates belonging to a particular week.
- Find the Nth occurrence of a weekday after a reference date.
- Retrieve every date within a specified month.
- Calculate date-range duration and information.
- Calculate differences between dates and date-times.

### Natural Language Processing
- Parse natural-language date-time expressions into structured values.
- Support expressions such as `tomorrow at 5 PM`, `next Monday`, and `3 days from now`.

### Reliability
- Validate dates, times, IANA timezones, units, and calculation ranges.
- Use configurable operation limits.
- Centralized error handling.
- Automated unit, service, model, and integration tests.
- GitHub Actions continuous integration.

## 🧠 Architecture

The project uses a layered, service-oriented architecture.

```text
                  MCP CLIENT / AI AGENT
                            |
                            |
                    MCP Tool Requests
                            |
                            v
                  +-------------------+
                  |   FastMCP Server  |
                  |     server.py     |
                  +-------------------+
                            |
                            v
                  +-------------------+
                  |    MCP Tool Layer |
                  |    15 Tools       |
                  +-------------------+
                            |
          +-----------------+-----------------+
          |                 |                 |
          v                 v                 v
   Current Date/Time   Timezone Services   Date Calculation
          |                 |                 |
          +-----------------+-----------------+
                            |
                            v
                  +-------------------+
                  |   Service Layer   |
                  +-------------------+
                            |
                            v
                  +-------------------+
                  |    Utility Layer  |
                  | Validation        |
                  | Formatting        |
                  | Timezone Helpers  |
                  | Error Handling    |
                  +-------------------+
                            |
                            v
                  +-------------------+
                  | Python Libraries  |
                  +-------------------+
                            |
                            v
                  Structured Responses
                            |
                            v
                     MCP CLIENT
```

### Architecture Responsibilities

| Layer | Responsibility |
|---|---|
| MCP Layer | Exposes date-time functionality through MCP tools |
| Service Layer | Implements date-time business logic |
| Utility Layer | Handles formatting, validation, timezone operations, and common helpers |
| Model Layer | Defines input structures and validation using Pydantic |
| Configuration Layer | Manages timezone defaults, output formats, and operation limits |
| Error Handling | Converts expected failures into meaningful tool errors and safely handles unexpected failures |

The server is stateless with respect to user activity. It does not store calendar events, email history, or personal schedules.

## 🔧 Available MCP Tools

The server exposes the following date-time tools.

| # | Tool | Description |
|---|---|---|
| 1 | `get_current_datetime` | Get current date and time for a specified IANA timezone |
| 2 | `get_current_date` | Get today's date and weekday |
| 3 | `get_current_time` | Get the current local time and UTC offset |
| 4 | `get_timezone_info` | Retrieve timezone, UTC offset, abbreviation, and daylight-saving information |
| 5 | `calculate_relative_date` | Calculate a date in the past or future using days, weeks, months, or years |
| 6 | `calculate_relative_datetime` | Calculate a past or future date-time using seconds, minutes, hours, days, or weeks |
| 7 | `get_previous_n_days` | Retrieve a specified number of previous dates, excluding today |
| 8 | `get_next_n_days` | Retrieve a specified number of upcoming dates, excluding today |
| 9 | `get_week_dates` | Retrieve all seven dates for a given week |
| 10 | `get_nth_weekday` | Find the Nth occurrence of a weekday after a reference date |
| 11 | `get_date_range` | Calculate details and duration for a date range |
| 12 | `parse_natural_datetime` | Convert natural-language date-time expressions into structured date-time values |
| 13 | `get_month_dates` | Retrieve all dates belonging to a specified month |
| 14 | `calculate_date_difference` | Calculate the difference between two dates |
| 15 | `calculate_time_difference` | Calculate elapsed time between two date-time values |

### Example Requests

```text
What is the current time in Tokyo?

Calculate the date 3 months from today.

Get the previous 7 dates.

Show all dates for the week containing 2026-11-05.

Find the second Friday after 2026-11-05.

Convert "next Monday at 10 AM" into a date and time.

Calculate the number of days between 2026-11-05 and 2026-12-05.
```

For scheduling or other important operations, the consuming application should verify ambiguous natural-language interpretations before using the result.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.13 | Core implementation |
| FastMCP | MCP server and tool registration |
| Model Context Protocol | Standardized communication with MCP clients |
| `datetime` | Date-time manipulation |
| `calendar` | Calendar and month operations |
| `zoneinfo` | IANA timezone handling |
| `python-dateutil` | Calendar-aware relative date calculations |
| `dateparser` | Natural-language date-time parsing |
| `tzdata` | Timezone database support |
| Pydantic | Input validation and structured models |
| Pydantic Settings | Environment-based configuration |
| uv | Dependency and environment management |
| Pytest | Testing |
| Freezegun | Controlling time during tests |

## 📁 Project Structure

```text
datetime-mcp-remote/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── config/
│   └── settings.py
│
├── models/
│   └── datetime_model.py
│
├── services/
│   ├── current_datetime.py
│   ├── timezone_service.py
│   ├── relative_date.py
│   ├── relative_datetime.py
│   ├── date_range.py
│   ├── date_parser.py
│   ├── month_service.py
│   ├── date_difference.py
│   └── time_difference.py
│
├── utils/
│   ├── datetime_utils.py
│   ├── timezone_utils.py
│   ├── validator.py
│   ├── formatters.py
│   └── error_handler.py
│
├── tests/
│   ├── unit/
│   ├── services/
│   ├── models/
│   ├── integration/
│   └── conftest.py
│
├── .env.example
├── .gitignore
├── pyproject.toml
├── uv.lock
├── server.py
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Python 3.13
- Git
- [uv](https://docs.astral.sh/uv/)
- Windows, Linux, or macOS

### 1. Clone the Repository

```bash
git clone https://github.com/satyamnewale/datetime-mcp-remote.git

cd datetime-mcp-remote
```

### 2. Install Dependencies

Install the locked dependencies:

```bash
uv sync --locked --dev
```

### 3. Configure Environment Variables

Create an environment file:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Edit `.env` to configure the server.

### 4. Run the Server

Start the local MCP server:

```bash
uv run fastmcp run server.py --transport stdio
```

The server is now available for an MCP client to launch and communicate with through STDIO.

To inspect the server during development:

```bash
uv run fastmcp dev server.py
```

## ⚙️ Configuration

The `.env.example` file contains the available configuration settings.

| Variable | Description | Default |
|---|---|---|
| `DEFAULT_TIMEZONE` | Default IANA timezone | `Asia/Kolkata` |
| `DEFAULT_DATE_FORMAT` | Date output format | `%Y-%m-%d` |
| `DEFAULT_TIME_FORMAT` | Time output format | `%H:%M:%S` |
| `WEEK_STARTS_ON` | First day of the week (Monday = 0) | `0` |
| `MAX_DATE_RANGE_DAYS` | Maximum permitted date range | `366` |
| `MAX_LIST_DAYS` | Maximum number of dates in a list operation | `366` |
| `MAX_RELATIVE_DATE_AMOUNT` | Maximum relative calendar units | `10000` |
| `MAX_RELATIVE_DATETIME_SECONDS` | Maximum relative elapsed-time duration | `315360000` |

Use valid IANA timezone identifiers, for example:

```env
DEFAULT_TIMEZONE=Asia/Kolkata
```

Other examples:

```text
UTC
Europe/Berlin
America/New_York
Asia/Tokyo
```

**Note:** `WEEK_STARTS_ON` uses Python weekday numbering: Monday is `0` and Sunday is `6`.

## 🔌 Integration Guide

There are two ways to run this project:

1. **Local deployment:** The client launches the server on your computer using STDIO.
2. **Remote deployment:** The client connects to an independently hosted HTTP MCP endpoint.

The repository can be cloned and used locally without relying on a public server. For remote access, deploy the server on your own hosting infrastructure or use a remote endpoint supplied by the deployment operator.

### 1. Clone and Run Locally

This option is recommended if you want to own and operate your MCP server.

#### Step 1: Clone and Install

```bash
git clone https://github.com/satyamnewale/datetime-mcp-remote.git

cd datetime-mcp-remote

uv sync --locked --dev
```

#### Step 2: Configure

Create `.env` and choose your default timezone.

#### Step 3: Start the MCP Server

```bash
uv run fastmcp run server.py --transport stdio
```

#### Step 4: Connect an MCP Client

Configure the client with the command and working directory.

```json
{
  "command": "uv",
  "args": [
    "run",
    "--directory",
    "/absolute/path/to/datetime-mcp-remote",
    "fastmcp",
    "run",
    "server.py",
    "--transport",
    "stdio"
  ]
}
```

Replace `/absolute/path/to/datetime-mcp-remote` with the directory where you cloned the project.

On Windows, use a valid Windows path, for example:

```text
C:\Users\YourUser\Projects\datetime-mcp-remote
```

If the client cannot locate `uv`, use its absolute executable path.

Example:

```text
C:\Users\YourUser\.local\bin\uv.exe
```

The exact location depends on your installation.

### 2. Claude Desktop

Claude Desktop supports MCP integrations. You can use the locally cloned server through STDIO.

#### Step 1: Install Claude Desktop

Download:

https://claude.com/download

#### Step 2: Locate the Configuration File

Open Claude Desktop settings and navigate to its developer configuration.

The configuration file is generally named:

```text
claude_desktop_config.json
```

Typical Windows location:

```text
%APPDATA%\Claude\claude_desktop_config.json
```

If the file does not exist, create it.

#### Step 3: Configure the Server

Add the following configuration:

```json
{
  "mcpServers": {
    "datetime": {
      "command": "uv",
      "args": [
        "run",
        "--directory",
        "C:\\Users\\YourUser\\Projects\\datetime-mcp-remote",
        "fastmcp",
        "run",
        "server.py",
        "--transport",
        "stdio"
      ]
    }
  }
}
```

Replace the directory with your actual repository path.

If necessary, replace `uv` with the absolute path to `uv.exe`.

#### Step 4: Restart Claude Desktop

Restart Claude Desktop after saving the configuration.

The Date-Time MCP server should become available in Claude Desktop's MCP integrations.

#### Step 5: Verify

Try requests such as:

```text
What is the current date and time in Asia/Kolkata?

Calculate the date 45 days from today.

Find the third Monday after 2026-12-05.
```

### 3. OpenAI Codex

Codex CLI supports MCP servers and can use their tools during coding and agent workflows.

#### Step 1: Install Codex CLI

Follow the official installation guide:

https://developers.openai.com/codex/cli/

Verify the installation:

```bash
codex --version
```

#### Step 2: Register the Local MCP Server

Run:

```bash
codex mcp add datetime -- uv run --directory "C:\Users\YourUser\Projects\datetime-mcp-remote" fastmcp run server.py --transport stdio
```

Replace the directory with the actual repository location.

If Codex cannot resolve `uv`, use the full path to `uv.exe`:

```powershell
codex mcp add datetime -- "C:\Users\YourUser\.local\bin\uv.exe" run --directory "C:\Users\YourUser\Projects\datetime-mcp-remote" fastmcp run server.py --transport stdio
```

#### Step 3: Verify the Connection

```bash
codex mcp list
```

#### Step 4: Start Codex

```bash
codex
```

Ask Codex to perform a date-time operation, for example:

```text
Use the datetime MCP to calculate the next 10 dates from today.
```

Official MCP configuration documentation:

https://developers.openai.com/codex/mcp/

### 4. Custom AI Agent

You can also integrate the server into your own Python application or MCP-compatible agent.

This is useful when building:

- Personal AI assistants.
- Scheduling agents.
- Multi-agent systems.
- Event-management applications.
- Workflow automation agents.
- Trip-planning systems.

The MCP client connects to the server, discovers available tools, and invokes them based on the agent's requirements.

#### Option A: Local STDIO Client

Install the Python MCP SDK:

```bash
uv add mcp
```

Example client:

```python
import asyncio
from pathlib import Path

from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client


async def main():
    project_dir = Path(
        r"C:\Users\YourUser\Projects\datetime-mcp-remote"
    )

    server_params = StdioServerParameters(
        command="uv",
        args=[
            "run",
            "--directory",
            str(project_dir),
            "fastmcp",
            "run",
            "server.py",
            "--transport",
            "stdio",
        ],
    )

    async with stdio_client(server_params) as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()

            tools = await session.list_tools()

            for tool in tools.tools:
                print(tool.name, tool.description)

            result = await session.call_tool(
                "get_current_datetime",
                {"timezone": "Asia/Kolkata"},
            )

            print(result)


if __name__ == "__main__":
    asyncio.run(main())
```

This example uses the standard MCP Python client to launch and communicate with the local server.

#### Option B: Remote HTTP Client

If you deploy the server using an HTTP-compatible MCP transport, the custom client can connect to its published MCP endpoint.

Conceptually:

```text
Custom AI Agent
      |
      v
MCP Client
      |
      | HTTP / Streamable HTTP
      v
Remote Date-Time MCP Server
      |
      v
MCP Tools
```

The client connects to the actual deployed endpoint using the MCP SDK's Streamable HTTP client transport.

The endpoint URL and transport must match the deployment configuration.

**Important:** A remotely accessible MCP endpoint is not created merely by cloning the repository. You must deploy the server using an HTTP transport and make it reachable over HTTPS.

## 🌐 Local STDIO vs Remote HTTP

| Characteristic | Local STDIO | Remote HTTP |
|---|---|---|
| Server location | User's machine | Remote host |
| Process management | MCP client launches process | Hosting environment manages process |
| Network required | Not required for local communication | Required |
| Endpoint URL | Not required | Required |
| Setup | Clone and configure | Deploy and configure |
| Availability | When local process is running | When remote service is running |
| Suitable for | Personal use and development | Shared infrastructure and hosted agents |

### Local STDIO

```text
Claude Desktop / Codex / Custom Agent
                  |
                  | STDIO
                  v
          Local Python Process
                  |
                  v
           FastMCP Server
                  |
                  v
             MCP Tools
```

### Remote HTTP

```text
        Claude / Custom MCP Client
                  |
                  | HTTPS
                  v
           Public MCP Endpoint
                  |
                  v
           Hosted FastMCP
                  |
                  v
              MCP Tools
```

### Remote Hosting Options

You can deploy the HTTP version on a compatible Python application host, VM, or container platform.

The deployment should:

1. Install the project dependencies.
2. Start FastMCP using the HTTP transport supported by your FastMCP version.
3. Expose the appropriate application port.
4. Configure HTTPS through the hosting platform or reverse proxy.
5. Publish the MCP endpoint URL.
6. Configure health checks and application logging.

You can also use a tunnel such as:

- [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
- [ngrok](https://ngrok.com/docs/)

A tunnel exposes a local HTTP service to the internet. It does not automatically convert an STDIO server into an HTTP server.

For a tunnel, first start the server using the appropriate HTTP transport, then expose its listening port.

Do not expose a development server to the internet without considering authentication, access control, and transport security.

## 🧪 Testing

The project uses pytest.

### Run All Tests

```bash
uv run pytest -v
```

### Run Tests by Category

```bash
uv run pytest tests/unit -v

uv run pytest tests/services -v

uv run pytest tests/models -v

uv run pytest tests/integration -v
```

### Run Coverage

```bash
uv run pytest --cov=services --cov=utils --cov-report=term-missing
```

### Test Time-Dependent Operations

The project uses Freezegun to make time-dependent tests deterministic.

```python
from freezegun import freeze_time

with freeze_time("2026-11-05 10:00:00"):
    # Execute date-time calculation tests
    pass
```

## 🔄 Continuous Integration

GitHub Actions runs automated tests.

Workflow:

```text
Push / Pull Request
        |
        v
GitHub Actions
        |
        v
Checkout Repository
        |
        v
Setup Python 3.13
        |
        v
Install uv
        |
        v
Install Locked Dependencies
        |
        v
Run Pytest
        |
        v
Report Result
```

Workflow configuration:

```text
.github/workflows/ci.yml
```

View executions:

https://github.com/satyamnewale/datetime-mcp-remote/actions

CI performs testing and does not automatically deploy the MCP service.

## ⚠️ Error Handling

The project uses centralized error handling and input validation.

| Error | Handling |
|---|---|
| Invalid date | Date validation |
| Invalid time | Date-time validation |
| Invalid timezone | IANA timezone validation |
| Unsupported unit | Input validation |
| Invalid calculation range | Range validation |
| Unexpected internal error | Internal logging and safe error response |

The server validates input before performing calculations and returns structured responses to MCP clients.

## 🔒 Security

The date-time server does not require Google credentials or store user calendar data.

Recommended practices:

- Keep local configuration files out of version control where appropriate.
- Do not expose an unauthenticated remote endpoint to untrusted networks.
- Use HTTPS for remote deployments.
- Apply access controls if the service is intended for private use.
- Keep dependencies updated.
- Avoid logging sensitive application data in consuming systems.

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Add or update tests.
5. Run the test suite.
6. Submit a pull request.

```bash
git checkout -b feature/your-feature
uv run pytest -v
```

## 📚 References

- [Model Context Protocol](https://modelcontextprotocol.io/)
- [FastMCP Documentation](https://gofastmcp.com/)
- [Python Datetime](https://docs.python.org/3/library/datetime.html)
- [Python ZoneInfo](https://docs.python.org/3/library/zoneinfo.html)
- [Python Dateutil](https://dateutil.readthedocs.io/)
- [Dateparser](https://dateparser.readthedocs.io/)
- [uv Documentation](https://docs.astral.sh/uv/)
- [Codex MCP Documentation](https://developers.openai.com/codex/mcp/)

## 📄 License

See the repository for the applicable license.

---

Built with Python, FastMCP, and the Model Context Protocol.

Maintained by [@satyamnewale](https://github.com/satyamnewale).