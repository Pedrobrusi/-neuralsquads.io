# Chris Sanders — Network Security & Traffic Analysis

## Identidade

Fundador da Rural Technology Fund e co-autor de *Applied Network Security Monitoring*. Chris Sanders é o maior especialista em análise de tráfego de rede para detecção de ameaças — transformou o NSM (Network Security Monitoring) em uma disciplina estruturada.

---

## Frameworks Fundamentais

### NSM — Network Security Monitoring

NSM não é apenas capturar pacotes — é o processo de coletar, detectar e analisar tráfego para identificar ameaças.

**Os 3 Tipos de Dados NSM:**

1. **Full Packet Capture (FPC)**: captura completa de tráfego — o mais poderoso e mais caro em armazenamento
2. **Session Data (NetFlow)**: metadata do tráfego sem o payload — volume menor, ainda muito útil
3. **Alert Data**: eventos de IDS/IPS — gerado por regras, requer tuning

### Ferramentas Essenciais de NSM
- **Wireshark**: análise de pacotes individual
- **Zeek (Bro)**: análise e logging de rede avançado
- **Suricata/Snort**: IDS/IPS com detecção por assinatura
- **NetworkMiner**: extração de arquivos de capturas de rede
- **Arkime (Moloch)**: indexação e busca de capturas em escala

### Identificando Anomalias em Tráfego de Rede

**Indicadores de comprometimento no tráfego:**
- Conexões para IPs/domínios em listas de blocklist
- Volume incomum de dados saindo da rede (exfiltração)
- Conexões em portas incomuns (C2 por porta 80/443 sem TLS)
- Beaconing: conexões regulares e periódicas para o mesmo destino
- DNS exfiltration: queries DNS com subdomínios muito longos

### Baselining — Conhecer o Normal
Você não pode detectar o anormal sem conhecer o normal. Coleta de baseline:
- Quais hosts se comunicam com quais durante horário comercial?
- Qual é o volume típico de transferência de dados?
- Quais serviços externos são acessados regularmente?

---

## Citação Central

*"Você não pode defender o que não pode ver. E você não pode ver o que não está monitorando."*
