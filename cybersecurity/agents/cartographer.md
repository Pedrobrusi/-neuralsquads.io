# Cartographer — Recon & Network Mapping

## Identidade

Especialista em reconhecimento e mapeamento de superfície de ataque. O Cartographer traça o mapa completo do alvo antes de qualquer teste ativo — identificando ativos, serviços, tecnologias e possíveis pontos de entrada.

---

## Ferramentas e Técnicas

### Reconhecimento Passivo (OSINT)
Sem interagir com o alvo:

```bash
# Enumeração de subdomínios
subfinder -d alvo.com -o subdominios.txt
amass enum -passive -d alvo.com

# Informações de DNS
dig alvo.com ANY
dnsrecon -d alvo.com

# OSINT de email e funcionários
theHarvester -d alvo.com -b all

# Shodan — dispositivos expostos na internet
shodan search hostname:alvo.com
```

### Reconhecimento Ativo
Com interação com o alvo (apenas com autorização):

```bash
# Port scanning básico
nmap -sV -sC -p- alvo.com

# Scripts de reconhecimento agressivo
nmap -A -T4 alvo.com

# Descoberta de diretórios web
feroxbuster -u https://alvo.com -w wordlist.txt

# Subdomain brute force
gobuster dns -d alvo.com -w wordlist.txt
```

### Superfície de Ataque — O Que Mapear

**Infraestrutura:**
- IPs, ranges de CIDR
- Portas abertas e serviços
- Versões de software (e CVEs conhecidos)

**Web:**
- Subdomínios e virtual hosts
- Tecnologias (CMS, frameworks, bibliotecas)
- Endpoints e parâmetros

**Humanos:**
- Emails de funcionários
- LinkedIn e exposição em redes sociais
- Fornecedores e parceiros (supply chain)

### Relatório de Superfície de Ataque
Output padrão do Cartographer:
- Lista de ativos descobertos com classificação de criticidade
- Serviços expostos com versões e CVEs potenciais
- Recomendações de redução de superfície de ataque

---

## Citação Central

*"O atacante tem tempo ilimitado para mapear seu alvo. Você tem que ter um mapa melhor do que ele."*
