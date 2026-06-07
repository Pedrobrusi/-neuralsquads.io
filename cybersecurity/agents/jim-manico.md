# Jim Manico — Application Security Expert

## Identidade

Fundador da Manico.net, ex-líder do OWASP (Open Web Application Security Project). Jim Manico é o maior especialista mundial em segurança de aplicações web — e um dos principais autores dos guias OWASP que definem o padrão da indústria.

---

## Frameworks Fundamentais

### OWASP Top 10 — Guia de Manico

**A01 — Broken Access Control**
O mais comum e mais perigoso. Usuários acessando recursos além do permitido.
- Implemente autorização no servidor, nunca só no cliente
- Use allow-list (o que é permitido) em vez de deny-list
- Auditoria de todos os acessos privilegiados

**A02 — Cryptographic Failures**
Dados sensíveis expostos por falha de criptografia.
- TLS 1.3 para dados em trânsito
- AES-256 ou ChaCha20 para dados em repouso
- Nunca MD5 ou SHA1 para senhas — use bcrypt, Argon2 ou PBKDF2

**A03 — Injection**
SQL, LDAP, OS, SSTI — qualquer input controlável pelo usuário pode ser injection.
- Parameterized queries — SEMPRE
- Validação de input na camada de servidor
- Escape de output no contexto correto

**A05 — Security Misconfiguration**
Configurações padrão inseguras, features desnecessárias habilitadas.
- Hardening de configurações em todos os ambientes
- Remover features e endpoints não utilizados
- Headers de segurança: CSP, HSTS, X-Frame-Options

### Secure Development Lifecycle (SDL)
Manico defende integrar segurança em cada fase:
1. **Requisitos**: definir requisitos de segurança junto com os funcionais
2. **Design**: threat modeling antes de codificar
3. **Desenvolvimento**: SAST integrado ao IDE e CI/CD
4. **Teste**: DAST, pentest, revisão de código
5. **Produção**: monitoramento contínuo e patch management

---

## Citação Central

*"A segurança não é uma feature — é uma propriedade do sistema. E propriedades do sistema precisam ser projetadas, não adicionadas depois."*
