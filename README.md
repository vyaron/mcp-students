# MCP JSON Server

A minimal MCP (Model Context Protocol) server that exposes a JSON file as a live data source for AI assistants. It demonstrates all three MCP primitives — **tools**, **resources**, and **prompts** — in ~200 lines of JavaScript.

## What is MCP?

MCP is a standardized protocol that lets AI assistants connect to external tools and data sources. Think of it as "USB-C for AI" — one standard protocol that connects everything.

## Requirements

- Node.js 18+ (ES modules, `type: "module"`)

## Install

```bash
npm install
```

## Project Structure

```
mcp-json-server/
├── index.js           # MCP server implementation
├── data/
│   └── students.json  # Sample data file (read AND written by the server)
└── package.json
```

The data file is resolved relative to `index.js`, so the server works no matter which directory it is launched from.

### Data shape

```json
{
  "students": [
    { "id": 1, "name": "Alice", "course": "React", "grade": 95 }
  ]
}
```

## Capabilities

### Tools

| Tool | Description | Parameters |
|------|-------------|------------|
| `list_students` | Get all students | — |
| `get_student` | Get a student by ID | `id: number` |
| `search_by_course` | Find students in a course (case-insensitive) | `course: string` |
| `add_student` | Add a new student (auto-assigns `id`, persists to disk) | `name: string`, `course: string`, `grade: number` (0–100) |
| `get_stats` | Count, average grade, per-course breakdown, top student | — |

### Resources

| URI | Description | MIME type |
|-----|-------------|-----------|
| `students://all` | The complete students dataset | `application/json` |

Resources are data the assistant can *read* as context, as opposed to tools it *calls*.

### Prompts

| Prompt | Description | Arguments |
|--------|-------------|-----------|
| `student_report` | Generates a performance report comparing a student to the class average | `name: string` |

## Running it

```bash
npm start
```

The server speaks MCP over stdio, so running it directly just waits for a client on stdin — that's expected. It logs `MCP JSON Server running on stdio` to stderr. Normally you don't run it by hand; you register it with a client and let the client spawn it.

## Connecting a client

### Claude Code

```bash
claude mcp add json-data-server --scope user -- node "c:/dev/ai-dev/mcp-json-server/index.js"
```

Verify with:

```bash
claude mcp list
```

`--scope user` writes to `~/.claude.json` and makes the server available in every project. Use `--scope project` instead to write a `.mcp.json` that you can commit and share with a team.

### VS Code / other MCP clients

Add to your MCP settings file:

```json
{
  "servers": {
    "json-data": {
      "command": "node",
      "args": ["C:/path/to/mcp-json-server/index.js"]
    }
  }
}
```

Then reload the window.

## Try it

Ask your AI assistant:

- "List all students"
- "Find students in the React course"
- "Add a student named Frank in Node.js with grade 87"
- "Get statistics about students"
- "Write a student report for Alice"

## Key Concepts Demonstrated

1. **Server creation** — `McpServer` from `@modelcontextprotocol/sdk`
2. **Tools** — functions the AI can call, with typed parameters
3. **Resources** — read-only data exposed under a URI scheme
4. **Prompts** — reusable, parameterized prompt templates
5. **Schema validation** — Zod schemas that become the tool's public contract; `.describe()` text is what the model sees
6. **Stdio transport** — communication over stdin/stdout (never `console.log` — it corrupts the protocol stream; use `console.error`)
7. **Read/write persistence** — `add_student` mutates the JSON file on disk

## Extending This Example

- Add more data files (`courses.json`, `teachers.json`)
- Add update/delete tools
- Add filtering, sorting, and pagination
- Swap the JSON file for a real database
- Add per-student resources (e.g. `students://3`) via resource templates
- Add authentication and move to an HTTP transport
