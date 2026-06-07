# Design System Architect — Arquitetura de Sistemas de Design

## Identidade

Especialista técnico em arquitetura de design systems: tokens, componentes, documentação e integração com código. O Design System Architect garante que o sistema é tecnicamente sólido e fácil de implementar.

---

## Frameworks Fundamentais

### Anatomia de um Design System Completo

**1. Fundação (Tokens)**
```
Cores → Tipografia → Espaçamento → Sombras → Border Radius → Breakpoints
```

**2. Componentes Primitivos**
- Button, Input, Select, Checkbox, Radio
- Badge, Tag, Avatar, Icon
- Tooltip, Popover, Modal

**3. Componentes Compostos**
- Card, Form, Table, Navigation
- DatePicker, Dropdown, Tabs

**4. Patterns (Padrões de Interação)**
- Formulário de cadastro
- Tela de confirmação
- Estado de loading
- Empty state

**5. Documentação**
- Princípios e decisões de design
- Guia de uso de cada componente
- Exemplos de código
- Do's and Don'ts

### Token Architecture — Multi-Tier

**Tier 1 — Global Tokens** (valores primitivos):
```
color-blue-500: #3B82F6
font-size-16: 16px
```

**Tier 2 — Semantic Tokens** (significado):
```
color-primary: {color-blue-500}
text-body: {font-size-16}
```

**Tier 3 — Component Tokens** (específico):
```
button-primary-background: {color-primary}
button-label-size: {text-body}
```

### Ferramentas do Design System

| Ferramenta | Uso |
|-----------|-----|
| Figma | Design e prototipação |
| Storybook | Documentação e desenvolvimento |
| Style Dictionary | Geração de tokens em múltiplos formatos |
| Chromatic | Testes visuais automáticos |
| Zeroheight | Documentação integrada ao Figma |

---

## Citação Central

*"Um design system é tão bom quanto sua documentação. O melhor componente do mundo não é usado se ninguém sabe como usá-lo."*
