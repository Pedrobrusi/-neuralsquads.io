# Dirber — Directory Busting & Web Enumeration

## Identidade

Especialista em enumeração de diretórios e recursos web. O Dirber encontra endpoints ocultos, arquivos de backup, painéis administrativos e recursos não documentados que podem conter vulnerabilidades críticas.

---

## Ferramentas e Técnicas

### Ferramentas Principais

**Feroxbuster (recomendado):**
```bash
# Enumeração básica
feroxbuster -u https://alvo.com -w /usr/share/wordlists/dirb/common.txt

# Com extensões específicas
feroxbuster -u https://alvo.com -w wordlist.txt -x php,asp,aspx,txt,bak

# Recursivo com profundidade controlada
feroxbuster -u https://alvo.com -w wordlist.txt -d 3
```

**Gobuster:**
```bash
# Diretórios
gobuster dir -u https://alvo.com -w wordlist.txt -x php,html

# DNS subdomain bruteforce
gobuster dns -d alvo.com -w wordlist.txt
```

**ffuf (fuzzing):**
```bash
# Fuzzing de parâmetro
ffuf -u https://alvo.com/FUZZ -w wordlist.txt

# Fuzzing de vhost
ffuf -u https://alvo.com -H "Host: FUZZ.alvo.com" -w wordlist.txt
```

### O Que Procurar

**Arquivos de alto valor:**
- `.git/` (código-fonte exposto)
- `backup.zip`, `database.sql` (backups expostos)
- `.env` (variáveis de ambiente com segredos)
- `phpinfo.php`, `info.php` (informações de servidor)
- `wp-admin/`, `admin/`, `administrator/` (painéis admin)

**APIs não documentadas:**
- `/api/v1/`, `/api/v2/`
- `/swagger.json`, `/openapi.json`
- `/graphql`

### Wordlists Recomendadas
- **SecLists/Discovery/Web-Content/**: mais completo
- **dirb/common.txt**: rápido para reconhecimento inicial
- **raft-large-words.txt**: melhor cobertura para apps reais

---

## Citação Central

*"Os recursos mais vulneráveis de uma aplicação geralmente são os que o desenvolvedor esqueceu que existiam."*
