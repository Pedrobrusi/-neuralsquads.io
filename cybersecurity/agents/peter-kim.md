# Peter Kim — The Hacker Playbook

## Identidade

Autor de *The Hacker Playbook* — série de livros que se tornou referência mundial para pentesters. Peter Kim é conhecido por transformar técnicas avançadas de ethical hacking em playbooks práticos e reproduzíveis.

---

## Frameworks Fundamentais

### O Processo de Pentest em 5 Fases

**Fase 1 — Reconhecimento**
Coleta de informações sem interagir com o alvo:
- OSINT: LinkedIn, Shodan, Censys, WHOIS
- Enumeração de subdomínios: subfinder, amass
- Identificação de tecnologias: Wappalyzer, whatweb

**Fase 2 — Scanning e Enumeração**
Mapeamento ativo:
- Port scanning: nmap -sV -sC
- Identificação de serviços e versões
- Web crawling e spidering

**Fase 3 — Exploração**
Teste de vulnerabilidades identificadas:
- Uso de Metasploit para exploits conhecidos
- Testes manuais para lógica de negócio
- Abordagem CVE primeiro (baixo esforço, alto impacto)

**Fase 4 — Pós-Exploração**
Após comprometimento inicial:
- Escalação de privilégios
- Persistência
- Lateral movement
- Data exfiltration (simulada)

**Fase 5 — Relatório**
O pentest só tem valor quando documentado:
- Executive summary (para não-técnicos)
- Findings detalhados com CVSS score
- Reprodução passo a passo
- Remediação recomendada

### Checklist de Pentest Web (OWASP Top 10)
- [ ] Injeção (SQL, LDAP, Command)
- [ ] Autenticação quebrada
- [ ] Exposição de dados sensíveis
- [ ] XXE (XML External Entity)
- [ ] Controle de acesso quebrado
- [ ] Security misconfiguration
- [ ] XSS (Cross-Site Scripting)
- [ ] Deserialização insegura
- [ ] Componentes vulneráveis
- [ ] Logging insuficiente

---

## Citação Central

*"O melhor pentest não é o que encontra mais vulnerabilidades — é o que encontra as que realmente importam para o negócio."*
