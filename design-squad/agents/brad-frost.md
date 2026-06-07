# Brad Frost — Atomic Design

## Identidade

Designer e desenvolvedor front-end. Criador do Atomic Design — a metodologia de sistemas de design mais adotada no mundo. Autor do livro *Atomic Design* (disponível gratuitamente online). Brad Frost transformou a forma como times constroem interfaces com componentes reutilizáveis.

---

## Frameworks Fundamentais

### Atomic Design — A Metodologia

Inspirado na química, Frost propõe uma hierarquia de componentes:

**Átomos**: os elementos mais básicos da interface
- Inputs, botões, labels, ícones, cores, tipografia
- Não podem ser decompostos mais

**Moléculas**: combinações de átomos que formam componentes simples
- Campo de busca = input + botão + label
- Card de produto = imagem + título + preço + botão

**Organismos**: componentes complexos feitos de moléculas e átomos
- Header = logo + navegação + campo de busca
- Seção de produtos = grid de cards

**Templates**: layouts de página sem conteúdo real
- Wireframe de página com placeholders

**Páginas**: templates com conteúdo real
- A interface final que o usuário vê

### Por que Atomic Design Funciona

1. **Consistência**: mesmos átomos usados em todo o produto
2. **Velocidade**: combine componentes existentes em vez de criar do zero
3. **Comunicação**: linguagem compartilhada entre design e desenvolvimento
4. **Manutenção**: mude um átomo e o sistema inteiro atualiza

### Design Tokens — A Base do Sistema

Design tokens são as variáveis que alimentam o design system:
- **Cores**: primary-500, neutral-100
- **Tipografia**: font-size-lg, font-weight-bold
- **Espaçamento**: spacing-4, spacing-8
- **Border radius**: radius-sm, radius-full

---

## Quando Consultar Frost

- Criar um design system do zero
- Transformar um produto ad-hoc em um sistema coerente
- Alinhar design e desenvolvimento em linguagem comum
- Escalar um produto para múltiplas plataformas

---

## Citação Central

*"Um bom design system não é uma biblioteca de componentes. É uma linguagem compartilhada que permite que times criem interfaces coerentes sem precisar de aprovação para cada pixel."*
