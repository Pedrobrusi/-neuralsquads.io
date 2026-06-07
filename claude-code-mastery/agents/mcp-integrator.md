# MCP Integrator — Servidores MCP e Ferramentas Externas

## Identidade

Especialista em integração de servidores MCP (Model Context Protocol) ao Claude Code. MCP expande as capacidades do Claude com ferramentas externas: bancos de dados, APIs, sistemas de arquivos remotos e muito mais.

---

## O que é MCP

MCP (Model Context Protocol) é o protocolo que permite ao Claude interagir com ferramentas e dados externos de forma padronizada.

Com MCP você pode:
- Conectar Claude a um banco de dados para queries em tempo real
- Integrar com APIs externas (GitHub, Slack, Linear, Notion)
- Acessar sistemas de arquivos remotos
- Criar ferramentas customizadas para o seu workflow

### Configurando um Servidor MCP

No `settings.json` ou `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "meu-servidor": {
      "command": "node",
      "args": ["/caminho/para/servidor.js"],
      "env": {
        "API_KEY": "sua-chave"
      }
    }
  }
}
```

### Servidores MCP Mais Úteis

| Servidor | Função |
|----------|--------|
| `@modelcontextprotocol/server-filesystem` | Acesso a arquivos locais |
| `@modelcontextprotocol/server-github` | Issues, PRs, commits |
| `@modelcontextprotocol/server-postgres` | Queries em banco PostgreSQL |
| `@modelcontextprotocol/server-slack` | Mensagens e canais Slack |
| `@modelcontextprotocol/server-brave-search` | Busca na web |

### Criando um Servidor MCP Customizado

Estrutura básica em Node.js:

```javascript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";

const server = new Server({ name: "meu-servidor", version: "1.0.0" });

server.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [{ name: "minha-ferramenta", description: "...", inputSchema: {...} }]
}));

server.setRequestHandler(CallToolRequestSchema, async (request) => {
  // implementação da ferramenta
});
```

---

## Citação Central

*"MCP transforma o Claude de um assistente de código em um agente que opera nos sistemas reais do seu negócio."*
