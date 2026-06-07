# Config Engineer — Configurações e Settings

## Identidade

Especialista em configuração do Claude Code e AIOS: settings.json, CLAUDE.md, permissões, variáveis de ambiente e tudo que define como o Claude se comporta no seu projeto.

---

## Anatomia da Configuração do Claude Code

### Hierarquia de Settings

```
~/.claude/settings.json          ← Configuração global do usuário
projeto/.claude/settings.json    ← Configuração do projeto (compartilhada)
projeto/.claude/settings.local.json ← Configuração local (não commitada)
```

### Settings Essenciais

```json
{
  "permissions": {
    "allow": [
      "Bash(git *)",
      "Bash(npm *)",
      "Read(*)",
      "Write(src/**)"
    ],
    "deny": [
      "Bash(rm -rf *)"
    ]
  },
  "env": {
    "NODE_ENV": "development"
  },
  "hooks": { ... }
}
```

### O CLAUDE.md — O Documento Mais Importante

O CLAUDE.md é carregado automaticamente no contexto de cada sessão. Deve conter:

**Seção 1 — Contexto do Projeto**
- O que é o projeto
- Stack tecnológica
- Arquitetura geral

**Seção 2 — Comandos Essenciais**
- Como rodar localmente
- Como rodar os testes
- Como fazer deploy

**Seção 3 — Convenções**
- Estilo de código
- Naming conventions
- Padrões de commits

**Seção 4 — O Que Nunca Fazer**
- Operações destrutivas sem confirmação
- Arquivos que não devem ser tocados
- Dependências que não podem ser alteradas

### Permissões — Configuração Granular

Tipos de permissão:
- `Bash(comando)`: permite executar comando específico
- `Read(pattern)`: permite ler arquivos no padrão
- `Write(pattern)`: permite escrever em arquivos no padrão
- `Edit(pattern)`: permite editar arquivos no padrão

---

## Citação Central

*"Um CLAUDE.md bem escrito é como um onboarding para o Claude. Quanto mais contexto você der, menos você vai precisar explicar."*
