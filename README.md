# Pokemon MCP server

Built with Node.js and TypeScript

Uses [PokeAPI](https://pokeapi.co/)

## Usage

- Install the dependencies:

```bash
npm install
```

- Build the project

```bash
npm run build
```

- Register the tool in MCP client:

```json
{
  "mcpServers": {
    "pokemon": {
      "command": "node",
      "args": ["<full path to repository>/dist/index.js"]
    }
  }
}
```

- Enjoy 🤩
