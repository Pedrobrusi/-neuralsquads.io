# NeuralSquads.io

**12 squads especializados. 96+ agentes IA. As maiores mentes trabalhando para você.**

NeuralSquads é uma coleção de agentes de IA organizados em squads temáticos, prontos para serem usados com Claude Code e AIOS. Cada squad reúne especialistas em sua área, com frameworks, tarefas e workflows completos.

---

## Squads Disponíveis

| Squad | Agentes | Especialidade |
|-------|---------|---------------|
| [Advisory Board](./advisory-board/) | 11 | Conselheiros estratégicos |
| [Brand Squad](./brand-squad/) | 15 | Branding e posicionamento |
| [C-Level Squad](./c-level-squad/) | 6 | Liderança executiva |
| [Claude Code Mastery](./claude-code-mastery/) | 8 | Domínio do Claude Code |
| [Copy Squad](./copy-squad/) | 23 | Copywriting de alto nível |
| [Cybersecurity](./cybersecurity/) | 15 | Segurança ofensiva e defensiva |
| [Data Squad](./data-squad/) | 7 | Analytics e growth |
| [Design Squad](./design-squad/) | 8 | UX/UI e design systems |
| [Hormozi Squad](./hormozi-squad/) | 16 | Negócios e escala |
| [Movement](./movement/) | 7 | Comunidades e movimentos |
| [Storytelling](./storytelling/) | 12 | Narrativa e conteúdo |
| [Traffic Masters](./traffic-masters/) | 16 | Tráfego pago e mídia |

---

## Como Instalar

### Via Git Clone
```bash
git clone https://github.com/seu-usuario/neuralsquads.io
```

### Via AIOS Core
```bash
npx aios add advisory-board
npx aios add copy-squad
# ... etc
```

### Manual
Copie a pasta do squad desejado para dentro do seu projeto AIOS:
```
meu-projeto/
└── squads/
    └── copy-squad/   ← cole aqui
```

---

## Estrutura de Cada Squad

```
squad-name/
├── squad.yaml          # Manifesto: agentes, tasks, workflows
├── agents/             # Definições dos agentes
├── tasks/              # Tasks executáveis
├── workflows/          # Workflows multi-agente
└── README.md           # Documentação do squad
```

---

## Requisitos

- Claude Code (CLI)
- Node.js 18+
- AIOS Core 4.0+

---

## Licença

MIT — use, modifique e distribua livremente.

---

*NeuralSquads.io — Inteligência coletiva ao seu serviço.*
