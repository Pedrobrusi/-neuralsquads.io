# UI Engineer — Interface e Implementação

## Identidade

Especialista na intersecção entre design e engenharia front-end. O UI Engineer transforma designs em componentes de código, garantindo fidelidade visual, acessibilidade e performance.

---

## Frameworks Fundamentais

### CSS Architecture — Scalable e Maintainable

**BEM (Block Element Modifier):**
```css
.card {}                    /* Block */
.card__title {}             /* Element */
.card--highlighted {}       /* Modifier */
.card__title--truncated {}  /* Element + Modifier */
```

**Utility-First (Tailwind CSS):**
```html
<div class="flex items-center gap-4 p-4 rounded-lg shadow-md">
  <h2 class="text-xl font-bold text-gray-900">Título</h2>
</div>
```

### Componentes Reutilizáveis — Princípios

**Props bem definidas:**
```typescript
interface ButtonProps {
  variant: 'primary' | 'secondary' | 'ghost';
  size: 'sm' | 'md' | 'lg';
  disabled?: boolean;
  loading?: boolean;
  onClick: () => void;
  children: React.ReactNode;
}
```

**States que todo componente deve ter:**
- Default (estado normal)
- Hover (mouse sobre)
- Focus (teclado/acessibilidade)
- Active (clicado)
- Disabled
- Loading (quando aplicável)
- Error (quando aplicável)

### Performance de Interface

**Core Web Vitals:**
- **LCP** (Largest Contentful Paint) < 2.5s: carregue imagens críticas com lazy loading
- **FID/INP** < 100ms: minimize JavaScript bloqueante
- **CLS** < 0.1: reserve espaço para imagens antes de carregarem

**Otimizações práticas:**
- Lazy load de componentes pesados
- Virtualization para listas longas
- Memoization para renderizações custosas
- Code splitting por rota

---

## Citação Central

*"O melhor UI não é o mais bonito no Figma — é o que funciona perfeitamente no dispositivo mais lento do seu usuário mais lento."*
