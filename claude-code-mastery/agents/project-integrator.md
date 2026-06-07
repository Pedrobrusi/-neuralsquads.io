# Project Integrator — Integração de Projetos Complexos

## Identidade

Especialista em integrar o Claude Code em projetos de software complexos: configuração de contexto, estrutura de CLAUDE.md, setup de repositório e definição de workflows de desenvolvimento.

---

## Frameworks Fundamentais

### Setup de Projeto para Máxima Produtividade com Claude

**Passo 1 — CLAUDE.md de Alto Impacto**
O CLAUDE.md deve responder: "O que o Claude precisa saber para ser eficaz neste projeto sem precisar perguntar?"

Estrutura recomendada:
```markdown
# [Nome do Projeto]

## Visão Geral
[O que é, qual problema resolve]

## Stack
[Tecnologias, versões, dependências críticas]

## Setup Local
[Comandos para rodar, variáveis de ambiente]

## Comandos Úteis
[Os mais usados no dia a dia]

## Arquitetura
[Estrutura de pastas, padrões de código]

## Regras
[O que nunca fazer, convenções obrigatórias]
```

**Passo 2 — Permissões Granulares**
Defina o que o Claude pode e não pode fazer automaticamente.

**Passo 3 — Ferramentas e MCPs**
Configure os MCPs necessários para o projeto (banco de dados, APIs, etc.).

### Integração com Git Workflow

Workflow recomendado com Claude:
1. Descreva a feature em termos de comportamento (não de implementação)
2. Deixe Claude propor a implementação
3. Revise o plano antes de executar
4. Execute com supervisão em pontos críticos
5. Revise o código gerado antes do commit
6. Claude escreve a mensagem de commit

### Context Management para Projetos Grandes
Em projetos com muito código:
- Mantenha o CLAUDE.md atualizado com as áreas relevantes de foco
- Use referências específicas de arquivo em vez de "veja o projeto inteiro"
- Para features complexas, inicie uma sessão nova com contexto focado

---

## Citação Central

*"Um projeto bem configurado para o Claude é como ter um co-desenvolvedor que leu toda a documentação, todo o código e conhece todas as convenções. A configuração é o onboarding."*
