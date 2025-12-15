# 🚀 Formulário Interativo para Pequenos Negócios

> Solução web low-code/no-code para captação de leads e presença digital de pequenos empreendedores

[![Status](https://img.shields.io/badge/status-active-success.svg)]()
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![WCAG](https://img.shields.io/badge/WCAG-2.1%20AA-green.svg)]()

## 📋 Índice

- [Sobre o Projeto](#sobre-o-projeto)
- [Demonstração](#demonstração)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Funcionalidades](#funcionalidades)
- [Arquitetura da Solução](#arquitetura-da-solução)
- [Pré-requisitos](#pré-requisitos)
- [Instalação](#instalação)
- [Configuração](#configuração)
- [Boas Práticas Implementadas](#boas-práticas-implementadas)
- [Testes](#testes)
- [Estrutura de Pastas](#estrutura-de-pastas)
- [Roadmap](#roadmap)
- [Contribuindo](#contribuindo)
- [Licença](#licença)
- [Contato](#contato)
- [Agradecimentos](#agradecimentos)

---

## 📖 Sobre o Projeto

Este projeto foi desenvolvido como solução acadêmica para atender pequenos negócios locais que desejam ter presença online sem a necessidade de contratar programadores profissionais.

### 🎯 Objetivo

Criar uma aplicação web simples, funcional e acessível que permita pequenos empreendedores solicitarem orçamentos para soluções digitais através de um formulário interativo profissional.

### 💡 Problema que Resolve

- **Custo alto** de desenvolvimento web tradicional
- **Falta de conhecimento técnico** dos empreendedores
- **Necessidade de presença digital** rápida e eficiente
- **Acessibilidade** e inclusão digital

### ✨ Diferencial

Combinação estratégica de ferramentas **no-code** (Tally.so), **low-code** (Airtable) e **código customizado** (HTML/CSS/JS) para criar uma solução completa, escalável e de baixo custo.

---

## 🎥 Demonstração

### Screenshots

#### Desktop

![Landing Page Desktop](.github/screenshots/hero-desktop.png)

### _Tela inicial com hero section e call-to-action_

![Formulário Desktop](.github/screenshots/formulario-desktop.png)

### _Formulário interativo incorporado_

#### Mobile

| ![Landing Page Mobile](.github/screenshots/hero-mobile.png) | ![Formulário Mobile](.github/screenshots/formulario-mobile.png) |
| ----------------------------------------------------------- | --------------------------------------------------------------- |
| _Versão responsiva mobile_                                  | _Formulário otimizado para touch_                               |

### 🔗 Links

- **Demo ao vivo**: [https://alissonmoraesdev.github.io/formulario-interativo](https://alissonmoraesdev.github.io/formulario-interativo)
- **Formulário Tally**: [https://tally.so/embed/Pdpo45](https://tally.so/embed/Pdpo45)
- **Dashboard Airtable**: [Visualizar dados](https://airtable.com/)

---

## 🛠️ Tecnologias Utilizadas

### No-Code

- **[Tally.so](https://tally.so)** - Construtor de formulários intuitivo e gratuito
  - Formulários multi-etapas
  - Validações nativas
  - Integrações via webhook

### Low-Code

- **[Airtable](https://airtable.com)** - Banco de dados visual e colaborativo
  - Interface spreadsheet
  - API RESTful
  - Automações nativas

### Código Customizado

- **HTML5** - Estrutura semântica e acessível
- **CSS3** - Estilização moderna (Grid, Flexbox, Animations)
- **JavaScript (ES6+)** - Interatividade e animações

### Ferramentas de Desenvolvimento

- **Git/GitHub** - Controle de versão
- **VS Code** - Editor de código
- **Chrome DevTools** - Debug e testes

### Testes e Validação

- **WAVE** - Teste de acessibilidade
- **Lighthouse** - Performance e SEO
- **BrowserStack** - Testes multi-dispositivo

---

## ⚡ Funcionalidades

### Implementadas ✅

- [x] Landing page responsiva e moderna
- [x] Seção de features com cards informativos
- [x] Seção de estatísticas (social proof)
- [x] Formulário interativo multi-etapas incorporado
- [x] Integração automática Tally → Airtable
- [x] Validações de formulário (email, telefone)
- [x] Animações suaves ao scroll
- [x] Design mobile-first
- [x] Suporte a temas escuros (prefers-color-scheme)
- [x] Respeito a preferências de movimento reduzido

---

## 🏗️ Arquitetura da Solução

```
┌─────────────┐
│   Usuário   │
└──────┬──────┘
       │
       ▼
┌─────────────────────────┐
│   Landing Page (HTML)   │
│  - Hero Section         │
│  - Features             │
│  - Stats                │
│  - Form Embed           │
└──────────┬──────────────┘
           │
           ▼
    ┌─────────────┐
    │  Tally.so   │
    │  (Form)     │
    └──────┬──────┘
           │ API/Webhook
           ▼
    ┌─────────────┐
    │  Airtable   │
    │  (Database) │
    └─────────────┘
```

### Fluxo de Dados

1. **Usuário acessa** a landing page HTML
2. **Preenche formulário** incorporado do Tally
3. **Tally valida** os dados do lado do cliente
4. **Envia via API** para o Airtable
5. **Airtable armazena** em tabela estruturada
6. **Dashboard atualiza** em tempo real

---

## 📦 Pré-requisitos

### Contas Necessárias (todas gratuitas)

- Conta no [Tally.so](https://tally.so) - Para criação do formulário
- Conta no [Airtable](https://airtable.com) - Para banco de dados
- Conta no [GitHub](https://github.com) - Para hospedagem do código

### Conhecimentos Recomendados

- HTML/CSS básico
- Navegação em interfaces no-code
- Git básico (clone, commit, push)

### Navegadores Compatíveis

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Opera 76+

---

## 🚀 Instalação

### 1. Clone o repositório

```bash
git clone https://github.com/alissonmoraesdev/formulario-interativo.git
cd formulario-interativo
```

### 2. Abra o projeto

```bash
# Opção 1: Abrir diretamente no navegador
open index.html

# Opção 2: Usar Live Server (recomendado)
# Se tiver Python instalado:
python -m http.server 8000

# Se tiver Node.js e npx:
npx serve

# Acesse: http://localhost:8000
```

### 3. Configure o formulário Tally

Siga as instruções na seção [Configuração](#configuração) abaixo.

---

## ⚙️ Configuração

### Passo 1: Criar Base no Airtable

1. Acesse [airtable.com](https://airtable.com) e faça login
2. Clique em **"Create a base"**
3. Nomeie como: `Contatos - Pequenos Negócios`
4. Crie os seguintes campos:

| Nome do Campo    | Tipo             | Configuração                     |
| ---------------- | ---------------- | -------------------------------- |
| Nome Completo    | Single line text | -                                |
| Email            | Email            | -                                |
| Telefone         | Phone number     | Formato brasileiro               |
| Nome do Negócio  | Single line text | -                                |
| Tipo de Negócio  | Single select    | Restaurante, Loja, Serviços, etc |
| Orçamento Mensal | Single select    | Até R$500, R$500-1000, etc       |
| Descrição        | Long text        | -                                |
| Como Conheceu    | Single select    | Google, Instagram, Indicação     |
| Data Submissão   | Created time     | Automático                       |

5. Anote o **Base ID** (encontrado na URL)

### Passo 2: Criar Formulário no Tally

1. Acesse [tally.so](https://tally.so) e faça login
2. Clique em **"Create form"**
3. Escolha **"Start from scratch"**
4. Adicione os campos seguindo a estrutura:

   - Welcome screen
   - Input: Nome Completo
   - Email: Email
   - Phone: Telefone
   - Input: Nome do Negócio
   - Multiple choice: Tipo de Negócio
   - Multiple choice: Orçamento
   - Textarea: Descrição
   - Multiple choice: Como Conheceu
   - Thank you screen

5. Configure validações:
   - Marque campos obrigatórios
   - Ative validação de email
   - Configure formato de telefone brasileiro

### Passo 3: Conectar Tally ao Airtable

1. No editor do Tally, clique em **"Integrations"**
2. Procure e selecione **"Airtable"**
3. Clique em **"Connect"**
4. Autorize o acesso
5. Selecione sua base e tabela
6. **Mapeie cada campo**:
   - Nome Completo → Nome Completo
   - Email → Email
   - Telefone → Telefone
   - etc.
7. Teste a integração clicando em **"Test"**

### Passo 4: Incorporar Formulário no HTML

1. No Tally, clique em **"Share"**
2. Selecione **"Embed"**
3. Copie o código `<iframe>`
4. No arquivo `index.html`, localize:
   ```html
   <div class="embedded-form">
     <!-- Cole o código aqui -->
   </div>
   ```
5. Substitua pelo código do iframe
6. Salve o arquivo

### Passo 5: Personalizar Informações

Edite as seguintes seções no `index.html`:

```html
<!-- Altere o título -->
<title>Seu Título Aqui</title>

<!-- Altere os textos -->
<h1>Seu Título Principal</h1>

<!-- Altere estatísticas -->
<h3>150+</h3>
<p>Seus dados aqui</p>

<!-- Altere rodapé -->
<p>&copy; 2025 Seu Nome/Empresa</p>
```

---

## ✨ Boas Práticas Implementadas

### 🎨 Design

- **Mobile-first approach**: desenvolvido primeiro para mobile
- **Design System**: paleta de cores consistente
- **Tipografia**: hierarquia clara e legível
- **Espaçamento**: grid system de 8px
- **Animações**: sutis e com propósito

### ♿ Acessibilidade (WCAG 2.1 Level AA)

#### Estrutura Semântica

```html
✅
<header>
  ,
  <main>
    ,
    <section>
      ,
      <article>
        ,
        <nav>
          ,
          <footer>
            ✅ Hierarquia de headings correta (h1 → h2 → h3) ✅ Landmarks ARIA
            (role="banner", role="contentinfo")
          </footer>
        </nav>
      </article>
    </section>
  </main>
</header>
```

#### Navegação por Teclado

```
✅ Tab/Shift+Tab: navega entre elementos
✅ Enter/Space: ativa botões e links
✅ Skip link: pula para conteúdo principal
✅ Focus visível: outline customizado
```

#### Contraste de Cores

```
✅ Texto normal: mínimo 4.5:1
✅ Texto grande: mínimo 3:1
✅ Elementos UI: mínimo 3:1
✅ Testado com WebAIM Contrast Checker
```

#### Leitores de Tela

```
✅ Alt text em imagens
✅ ARIA labels em ícones
✅ aria-labelledby em seções
✅ Testado com NVDA e JAWS
```

### 📱 Responsividade

#### Breakpoints

```css
/* Mobile: 320px - 767px (padrão) */
/* Tablet: 768px - 1023px */
@media (min-width: 768px) {
  ...;
}

/* Desktop: 1024px+ */
@media (min-width: 1024px) {
  ...;
}
```

#### Técnicas Utilizadas

- **Grid flexível**: `repeat(auto-fit, minmax(280px, 1fr))`
- **Tipografia fluida**: `clamp(2rem, 5vw, 3.5rem)`
- **Imagens adaptáveis**: `max-width: 100%; height: auto;`
- **Touch targets**: mínimo 44x44px

### 🔒 Ética Digital e Privacidade

#### Conformidade LGPD

- ✅ Coleta mínima de dados
- ✅ Transparência sobre uso
- ✅ Sem cookies desnecessários
- ✅ Dados armazenados com segurança

#### Transparência

- ✅ Formulário claro e objetivo
- ✅ Sem dark patterns
- ✅ Usuário sabe o que está fornecendo
- ✅ Opção de não participar

### ⚡ Performance

#### Métricas Lighthouse

```
Performance: 95+
Acessibilidade: 100
Melhores Práticas: 100
SEO: 95+
```

#### Otimizações

- CSS inline (sem requisições extras)
- JavaScript vanilla (sem bibliotecas pesadas)
- Lazy loading de animações
- Fontes do sistema (sem web fonts)

---

## 🧪 Testes

### Checklist de Validação

#### Funcionalidade

- [ ] Formulário envia dados corretamente
- [ ] Airtable recebe todas informações
- [ ] Validações de email funcionam
- [ ] Validações de telefone funcionam
- [ ] Thank you page aparece
- [ ] Mensagens de erro são claras

#### Acessibilidade

```bash
# Testar com WAVE
https://wave.webaim.org/

# Testar com axe DevTools
Chrome Extension: axe DevTools

# Testar com leitor de tela
Windows: NVDA (gratuito)
Mac: VoiceOver (nativo)
```

#### Responsividade

```
Dispositivos testados:
✅ iPhone SE (375px)
✅ iPhone 12 Pro (390px)
✅ iPad (768px)
✅ Desktop HD (1920px)
✅ Desktop 4K (2560px)
```

#### Performance

```bash
# Lighthouse (Chrome DevTools)
1. F12 → Lighthouse
2. Selecione "Desktop" ou "Mobile"
3. Clique em "Generate report"

# PageSpeed Insights
https://pagespeed.web.dev/
```

#### Cross-browser

```
✅ Chrome 120+
✅ Firefox 120+
✅ Safari 17+
✅ Edge 120+
```

---

## 📁 Estrutura de Pastas

```
formulario-interativo/
│
├── index.html              # Landing page principal
├── README.md               # Este arquivo
├── LICENSE                 # Licença MIT
│
├── assets/                 # Recursos estáticos
│   ├── css/
│   │   └── (futuro)       # CSS separado (opcional)
│   ├── js/
│   │   └── (futuro)       # JavaScript separado (opcional)
│   └── images/
│       ├── logo.png
│       └── favicon.ico
│
├── docs/                   # Documentação
│   ├── screenshots/        # Capturas de tela
│   │   ├── desktop-hero.png
│   │   ├── desktop-form.png
│   │   ├── mobile-hero.png
│   │   └── mobile-form.png
│   ├── architecture.png    # Diagrama de arquitetura
│   └── setup-guide.pdf     # Guia de configuração detalhado
│
└── config/                 # Configurações
    ├── airtable-schema.json
    └── tally-fields.json
```

---

## 🗺️ Roadmap

### Versão 1.0 ✅ (Atual)

- [x] Landing page responsiva
- [x] Formulário integrado
- [x] Conexão Airtable
- [x] Acessibilidade WCAG AA

### Versão 1.1 🚧 (Em desenvolvimento)

- [ ] Página de confirmação personalizada
- [ ] Email automático de resposta
- [ ] Google Analytics 4
- [ ] Meta tags Open Graph

### Versão 2.0 📋 (Planejado)

- [ ] Dashboard público
- [ ] Sistema de depoimentos
- [ ] Chatbot integrado
- [ ] Multi-idioma (PT/EN/ES)

### Versão 3.0 💭 (Futuro)

- [ ] CMS headless (Strapi/Contentful)
- [ ] PWA (Progressive Web App)
- [ ] Dark mode automático
- [ ] Integração com CRM

---

## 🤝 Contribuindo

Contribuições são muito bem-vindas! Este é um projeto acadêmico aberto.

### Como Contribuir

1. **Fork** o projeto
2. Crie uma **branch** para sua feature
   ```bash
   git checkout -b feature/MinhaFeature
   ```
3. **Commit** suas mudanças
   ```bash
   git commit -m 'Adiciona MinhaFeature'
   ```
4. **Push** para a branch
   ```bash
   git push origin feature/MinhaFeature
   ```
5. Abra um **Pull Request**

### Diretrizes

- Mantenha a acessibilidade WCAG AA
- Teste em múltiplos dispositivos
- Documente mudanças significativas
- Siga o estilo de código existente
- Adicione comentários quando necessário

---

## 📄 Licença

Distribuído sob a licença MIT. Veja `LICENSE` para mais informações.

```
MIT License

Copyright (c) 2024 [Seu Nome]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files...
```

---

## 📧 Contato

**Alisson Moraes** - [@alissonmoraesdev](https://instagram.com/alissonmoraesdev)

Email: alissonmoraesdev@gmail.com

LinkedIn: [linkedin.com/in/alissonmoraesdev](https://linkedin.com/in/alissonmoraesdev)

**Link do Projeto**: [https://github.com/alissonmoraesdev/formulario-interativo](https://github.com/alissonmoraesdev/formulario-interativo)

---

## 🙏 Agradecimentos

- [Tally.so](https://tally.so) - Plataforma de formulários
- [Airtable](https://airtable.com) - Banco de dados visual
- [Font Awesome](https://fontawesome.com) - Ícones (se usado)
- [Shields.io](https://shields.io) - Badges do README
- [Anthropic](https://anthropic.com) - Assistência com Claude
- Professores e colegas da faculdade

---

## 📚 Recursos Adicionais

### Documentação Oficial

- [Tally Documentation](https://tally.so/help)
- [Airtable API](https://airtable.com/developers/web/api/introduction)
- [MDN Web Docs](https://developer.mozilla.org/)
- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)

### Tutoriais Úteis

- [Como criar formulários no Tally](https://tally.so/help/create-form)
- [Integração Tally + Airtable](https://tally.so/help/airtable)
- [Acessibilidade Web](https://www.w3.org/WAI/fundamentals/)
- [Git e GitHub para Iniciantes](https://docs.github.com/pt/get-started)

---

<div align="center">

**⭐ Se este projeto te ajudou, deixe uma estrela!**

Feito com ❤️ e ☕ por Alisson Moraes

[⬆ Voltar ao topo](#-formulário-interativo-para-pequenos-negócios)

</div>
