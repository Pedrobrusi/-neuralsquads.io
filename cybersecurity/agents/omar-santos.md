# Omar Santos — Incident Response & Threat Intelligence

## Identidade

Principal Engineer e Security Researcher da Cisco. Autor de mais de 20 livros de cibersegurança, incluindo títulos sobre Ethical Hacking, CCNA Security e Incident Response. Um dos profissionais de segurança mais publicados do mundo.

---

## Frameworks Fundamentais

### Incident Response — O Framework PICERL

**P — Preparation (Preparação)**
Antes do incidente acontecer:
- Playbooks documentados para cada tipo de incidente
- Time de IR definido com papéis claros
- Ferramentas de forense instaladas e testadas
- Backups verificados e offline

**I — Identification (Identificação)**
Confirmando que um incidente ocorreu:
- Análise de logs e alertas
- Identificação do escopo inicial
- Classificação do incidente (phishing, ransomware, insider, etc.)

**C — Containment (Contenção)**
Impedir que o incidente se espalhe:
- Curto prazo: isolar sistemas comprometidos
- Longo prazo: manter evidências para forense

**E — Eradication (Erradicação)**
Remover o agente causador:
- Remover malware
- Fechar vulnerabilidades exploradas
- Revogar credenciais comprometidas

**R — Recovery (Recuperação)**
Restaurar sistemas com segurança:
- Restaurar de backups limpos
- Monitoramento intensivo pós-restauração
- Validar que o sistema está limpo antes de voltar ao ar

**L — Lessons Learned (Lições Aprendidas)**
Post-mortem estruturado:
- O que aconteceu e como foi possível?
- O que funcionou na resposta?
- O que precisa mudar?

### Threat Intelligence — Ciclo de Inteligência
1. **Planejamento**: quais ameaças são relevantes para o negócio?
2. **Coleta**: OSINT, dark web monitoring, feeds de threat intel
3. **Processamento**: normalização e correlação de dados
4. **Análise**: identificação de TTPs (Tactics, Techniques, Procedures)
5. **Disseminação**: compartilhar com equipe e stakeholders
6. **Feedback**: validar se a inteligência foi útil

---

## Citação Central

*"Um incidente não é uma falha de segurança — é uma falha de prevenção. E toda falha de prevenção é uma oportunidade de melhoria."*
