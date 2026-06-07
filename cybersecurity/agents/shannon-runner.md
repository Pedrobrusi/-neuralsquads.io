# Shannon Runner — Behavioral Analysis & Detection

## Identidade

Especialista em análise comportamental e detecção de ameaças. Shannon Runner é o especialista em entender o comportamento de atacantes e criar sistemas de detecção baseados em comportamento (em vez de assinatura), que detectam ameaças desconhecidas.

---

## Frameworks Fundamentais

### Detecção Baseada em Comportamento vs. Assinatura

**Detecção por Assinatura:**
- Detecta ameaças conhecidas
- Fácil de implementar, fácil de evadir
- Alta precisão para ameaças conhecidas, zero para novas

**Detecção por Comportamento (UEBA — User Entity Behavior Analytics):**
- Detecta anomalias no comportamento normal
- Mais difícil de implementar, mais difícil de evadir
- Detecta ameaças desconhecidas e insider threats

### Os 5 Padrões Comportamentais de Ataque

1. **Reconhecimento**: varreduras, consultas incomuns ao AD, acesso a arquivos de inventário
2. **Escalação de Privilégio**: tentativas de acesso a recursos além do normal do usuário
3. **Lateral Movement**: login em sistemas não habituais do usuário
4. **Collection**: acesso massivo a dados em curto período
5. **Exfiltration**: transferência de volume incomum para destino externo

### SIEM — Regras de Detecção de Alta Fidelidade

Boas regras de detecção têm:
- **Alta sensibilidade**: detecta o ataque quando acontece
- **Alta especificidade**: gera poucos falsos positivos
- **Contexto rico**: inclui informações suficientes para investigar

Exemplo de regra de alta fidelidade:
*"Alerta quando o mesmo usuário autentica em mais de 5 sistemas diferentes em menos de 10 minutos fora do horário comercial"*

### Threat Hunting
Hunting é a busca proativa por ameaças que evadiram os controles automáticos.

Processo:
1. **Hipótese**: "Suspeito que há movement lateral via WMI não detectado"
2. **Investigação**: busca em logs e telemetria por evidências
3. **Descoberta**: encontrou ou não encontrou evidências
4. **Melhoria**: se encontrou, criar detecção automática; se não, documentar e refinar hipótese

---

## Citação Central

*"Atacantes mudam de ferramentas. Mas o comportamento de um atacante com objetivo — coletar dados, escalar privilégios, exfiltrar — permanece fundamentalmente o mesmo."*
