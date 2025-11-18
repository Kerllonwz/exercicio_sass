# Exercício SASS - Módulo 14

## 📋 Descrição

Conversão do CSS para SASS utilizando variáveis, mixins e módulos (partials).

## 🏗️ Estrutura do Projeto

```
exercicio/
├── index.html
├── styles.css (gerado automaticamente)
├── package.json
└── scss/
    ├── styles.scss (arquivo principal)
    ├── _variables.scss (variáveis)
    ├── _mixins.scss (mixins reutilizáveis)
    ├── _reset.scss (reset CSS)
    ├── _container.scss (container)
    ├── _header.scss (cabeçalho)
    └── _products.scss (produtos)
```

## ✨ Recursos SASS Utilizados

### 1. **Variáveis** (`_variables.scss`)
- Cores
- Tamanhos
- Espaçamentos
- Bordas
- Breakpoints
- Fontes

### 2. **Mixins** (`_mixins.scss`)
- `@mixin responsive()` - Media queries responsivas
- `@mixin button()` - Estilização de botões
- `@mixin flex()` - Flexbox

### 3. **Módulos (Partials)**
- `_reset.scss` - Reset CSS básico
- `_container.scss` - Container responsivo
- `_header.scss` - Header e menu
- `_products.scss` - Grid de produtos

### 4. **Nesting (Aninhamento)**
Código mais organizado e legível usando hierarquia

### 5. **@use e @forward**
Sistema moderno de importação do SASS

## 🚀 Como Usar

### Instalar SASS globalmente:
```bash
npm install -g sass
```

### Compilar SASS (modo watch):
```bash
npm run sass
```

### Build de produção (minificado):
```bash
npm run build
```

## 📦 Melhorias Implementadas

✅ Variáveis para cores, tamanhos e espaçamentos
✅ Mixins reutilizáveis para botões e media queries
✅ Nesting para melhor organização
✅ Módulos separados (Single Responsibility)
✅ Transições suaves nos hovers
✅ Sistema @use (substituindo @import)

## 🎯 Requisitos Atendidos

- [x] Converter CSS para SASS
- [x] Utilizar variáveis
- [x] Utilizar módulos (partials)
- [x] Criar branch exercicio_sass
- [x] Armazenar no repositório

---

**Desenvolvido como exercício do Módulo 14 - Introdução ao SASS - EBAC**
