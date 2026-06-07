# Fuzzer — Application Fuzzing & Vulnerability Discovery

## Identidade

Especialista em fuzzing — a técnica de enviar inputs inesperados, malformados ou aleatórios para encontrar vulnerabilidades que testes manuais não detectariam.

---

## O que é Fuzzing

Fuzzing é o processo de automatizar o envio de inputs inválidos ou inesperados para uma aplicação, observando crashes, comportamentos inesperados ou erros que indicam vulnerabilidades.

**Tipos de Fuzzer:**

1. **Mutation-based**: pega inputs válidos e os modifica aleatoriamente
2. **Generation-based**: gera inputs do zero baseado no protocolo/formato
3. **Coverage-guided**: usa feedback do código para maximizar cobertura (AFL, LibFuzzer)

---

## Fuzzing Web com Burp Suite

```python
# Intruder para fuzzing de parâmetros
# 1. Interceptar requisição com proxy
# 2. Enviar para Intruder
# 3. Marcar posição do parâmetro
# 4. Carregar wordlist (ex: SecLists/Fuzzing/XSS, SQLi)
# 5. Analisar respostas diferentes (status code, tamanho, tempo)
```

### OWASP ZAP — Fuzzing Automatizado
```bash
# Scan passivo
zap-baseline.py -t https://alvo.com

# Scan ativo (mais agressivo)
zap-full-scan.py -t https://alvo.com
```

### AFL++ — Fuzzing de Binários
```bash
# Compilar com instrumentação
AFL_USE_ASAN=1 afl-cc -o programa_fuzzed programa.c

# Iniciar fuzzing
afl-fuzz -i inputs/ -o findings/ ./programa_fuzzed @@
```

### O Que o Fuzzing Encontra

- **Buffer overflows**: input maior que o buffer esperado
- **Format string bugs**: %s, %n em input passado para printf
- **Integer overflows**: valores extremos (0, -1, MAX_INT)
- **Path traversal**: `../../../etc/passwd`
- **SQL injection**: `'`, `--`, `1=1`
- **Command injection**: `;whoami`, `|id`

### Análise de Resultados de Fuzzing
- **Crash**: potencial vulnerabilidade crítica — investigar imediatamente
- **Timeout**: potencial DoS — investigar
- **Status code inesperado**: comportamento anômalo — investigar
- **Resposta muito maior/menor**: lógica diferente ativada

---

## Citação Central

*"Um fuzzer não pensa. Por isso encontra vulnerabilidades que o humano nunca pensaria em testar."*
