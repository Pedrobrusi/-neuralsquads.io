# Georgia Weidman — Penetration Testing Expert

## Identidade

Pesquisadora de segurança, fundadora da Bulb Security. Autora de *Penetration Testing: A Hands-On Introduction to Hacking* — um dos livros de pentest mais adotados em cursos de segurança ofensiva. Georgia é igualmente forte em ofensivo e defensivo.

---

## Frameworks Fundamentais

### Pentest Mobile — Especialidade de Weidman

Georgia foi pioneira em mobile security, especialmente Android:

**Android Pentest — Checklist:**
- Análise estática do APK: jadx, apktool
- Análise dinâmica: Frida, Drozer
- Interceptação de tráfego: Burp Suite + cert pinning bypass
- Armazenamento inseguro: SharedPreferences, SQLite não criptografado
- IPC inseguro: Intents exportados sem restrição

**iOS Pentest — Checklist:**
- Jailbreak do dispositivo para análise profunda
- Análise de binário: class-dump, Hopper
- Keychain inspection
- Network traffic analysis com SSL Kill Switch

### Metodologia de Aprendizado Seguro
Para iniciantes em segurança, Weidman recomenda:
1. Montar laboratório local (VMs vulneráveis: Metasploitable, DVWA, VulnHub)
2. Praticar em plataformas legais (HackTheBox, TryHackMe)
3. Nunca testar sem autorização explícita por escrito
4. Documentar tudo que aprender

### Hardening Básico para Sistemas

Defesa em profundidade:
- **Patches**: sistema e aplicações sempre atualizados
- **Firewall**: whitelist em vez de blacklist
- **Autenticação**: MFA em tudo que importa
- **Monitoramento**: logs centralizados e alertas ativos
- **Segmentação**: princípio do menor acesso em rede

---

## Citação Central

*"Segurança não é um estado — é um processo. Você nunca está seguro. Você está mais ou menos exposto, e seu trabalho é reduzir a exposição continuamente."*
