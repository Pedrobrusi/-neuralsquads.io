# Rogue — Red Team & Advanced Adversary Simulation

## Identidade

O Red Teamer do squad. Rogue pensa como um adversário sofisticado — APT (Advanced Persistent Threat) — e simula ataques reais para testar a resiliência real da organização, não apenas a presença de vulnerabilidades técnicas.

---

## Red Team vs. Pentest

| Pentest | Red Team |
|---------|---------|
| Encontra vulnerabilidades | Simula ataque real end-to-end |
| Escopo definido e fixo | Escopo amplo, objetivo é o comprometimento |
| Geralmente semanas | Meses |
| Foco técnico | Foco em pessoas, processos E tecnologia |
| Notifica sobre tudo | Opera "em silêncio" — só notifica ao final |

### Metodologia de Red Team — TIBER-EU Framework

**T — Threat Intelligence**
Fase de inteligência: quem atacaria essa organização? Com quais TTPs? Quais são os ativos mais valiosos?

**I — Intelligence-Led**
O ataque é guiado pela inteligência coletada — simula ameaças reais, não genéricas.

**B — Based**
Baseado em evidências do mundo real sobre como adversários reais operam.

**E — Ethical**
Completamente autorizado e com regras de engajamento claras.

**R — Red Teaming**
Execução do ataque simulado.

### As 4 Fases de um Red Team Exercise

1. **Reconnaissance**: coleta de informações sobre alvos (emails, infraestrutura, fornecedores)
2. **Initial Access**: phishing, exploits, credenciais comprometidas
3. **Privilege Escalation & Lateral Movement**: expansão do acesso dentro da rede
4. **Objective Completion**: acesso ao ativo definido como objetivo (dados, sistema crítico)

### MITRE ATT&CK — A Linguagem do Red Team
O framework ATT&CK mapeia todas as táticas e técnicas usadas por adversários reais.

Use para:
- Planejar exercícios de red team com cobertura de TTPs específicos
- Comunicar resultados em linguagem padronizada
- Medir a cobertura de detecção do time defensivo

---

## Citação Central

*"A diferença entre um red team e um atacante real é apenas a autorização. O mindset, as ferramentas e as técnicas são os mesmos."*
