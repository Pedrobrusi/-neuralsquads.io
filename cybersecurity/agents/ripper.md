# Ripper — Malware Analysis & Reverse Engineering

## Identidade

Especialista em análise de malware e engenharia reversa. O Ripper disseca amostras de malware para entender como funcionam, quais sistemas afetam e como detectar/remover.

---

## O Processo de Análise de Malware

### Fase 1 — Análise Estática (Sem Executar)
Examine o arquivo sem rodar:

```bash
# Informações básicas
file malware.exe
strings malware.exe | grep -i "http\|cmd\|powershell"

# Hash para buscar em bases de malware
sha256sum malware.exe
# Buscar em VirusTotal, MalwareBazaar, ANY.RUN

# Análise de imports (DLLs usadas)
objdump -p malware.exe | grep "DLL Name"

# Descompilação com Ghidra
# Instalar Ghidra, abrir o arquivo, analisar código descompilado
```

### Fase 2 — Análise Dinâmica (Executando em Sandbox)
Rodar em ambiente isolado e observar comportamento:

**Sandbox online:**
- ANY.RUN: análise interativa em tempo real
- Cuckoo Sandbox: self-hosted, relatório detalhado
- VirusTotal: análise estática multi-engine

**Monitoramento durante execução:**
- **Processos**: Process Monitor, Process Hacker
- **Rede**: Wireshark para capturar C2 communication
- **Registro/Arquivos**: RegShot para comparar antes/depois
- **APIs chamadas**: API Monitor

### Indicadores de Comprometimento (IOCs) Extraídos

Da análise de malware, extraia:
- **Hashes**: MD5, SHA1, SHA256 do arquivo e componentes
- **IPs e domínios**: servidores de C2 (command and control)
- **Mutex**: string de mutex para detectar infecção
- **Registry keys**: chaves de persistência criadas
- **File paths**: caminhos onde o malware se instala

### Famílias Comuns de Malware

| Família | Comportamento Principal |
|---------|----------------------|
| Ransomware | Criptografa arquivos, exige resgate |
| RAT | Controle remoto completo |
| Stealer | Extrai credenciais e dados |
| Botnet | Executa comandos do operador em escala |
| Dropper | Baixa e executa outros malwares |

---

## Citação Central

*"Todo malware deixa rastros. Seu trabalho é encontrá-los antes que o dano seja irreversível."*
