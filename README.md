# README.md

# 🚀 Projeto ALCORP Contábil

Tema WordPress customizado desenvolvido com foco em:

* Alta performance (PageSpeed)
* SEO técnico avançado
* Estrutura modular
* LGPD
* Escalabilidade
* UX/UI premium
* Baixo uso de plugins
* Arquitetura limpa
* Responsividade
* Docker + Git

O projeto foi pensado para funcionar como um tema WordPress profissional e reutilizável, evitando dependência excessiva de plugins e priorizando organização, desempenho e manutenção simplificada.

---

# 🎯 Objetivo do Projeto

Desenvolver um site institucional premium para a ALCORP Contábil utilizando:

* WordPress customizado
* Bootstrap 4 local
* FontAwesome local
* Docker
* Git
* SCSS modular
* JavaScript modular
* Estrutura preparada para SEO e performance

O projeto será totalmente administrável pelo painel do WordPress.

---

# ⚙️ Tecnologias Utilizadas

## Back-end

* WordPress
* PHP 8.2
* MySQL 8

---

## Front-end

* Bootstrap 4.6.2 (local)
* FontAwesome (local)
* SCSS
* JavaScript modular
* HTML5

---

## Infraestrutura

* Docker
* Docker Compose
* Git
* Node.js
* NPM

---

# 📁 Estrutura do Projeto

```txt
alcorp-theme/
│
├── assets/
│   │
│   ├── src/
│   │   ├── scss/
│   │   │   ├── base/
│   │   │   ├── layout/
│   │   │   ├── components/
│   │   │   ├── pages/
│   │   │   ├── vendor/
│   │   │   └── style.scss
│   │   │
│   │   └── js/
│   │       ├── modules/
│   │       └── main.js
│   │
│   ├── dist/
│   │   ├── css/
│   │   ├── js/
│   │   └── webfonts/
│   │
│   └── img/
│       ├── uploads/
│       ├── placeholders/
│       ├── icons/
│       └── backgrounds/
│
├── inc/
│   ├── setup.php
│   ├── enqueue.php
│   ├── menus.php
│   ├── image-sizes.php
│   ├── customizer.php
│   ├── post-types.php
│   ├── meta-boxes.php
│   ├── forms.php
│   ├── newsletter.php
│   ├── lgpd.php
│   ├── security.php
│   ├── schema.php
│   ├── cron.php
│   ├── seo.php
│   └── helpers.php
│
├── template-parts/
│   ├── header/
│   ├── hero/
│   ├── sections/
│   ├── blog/
│   ├── forms/
│   └── footer/
│
├── templates/
│   ├── page-contato.php
│   ├── page-blog.php
│   ├── page-servicos.php
│   └── page-sobre.php
│
├── languages/
│
├── functions.php
├── front-page.php
├── home.php
├── single.php
├── archive.php
├── page.php
├── header.php
├── footer.php
├── index.php
├── style.css
├── package.json
├── package-lock.json
├── README.md
├── screenshot.png
└── .gitignore
```

---

# 🐳 Docker

## Arquivo Docker

```txt
alcorp-contabil.yml
```

# 🗄 Banco de Dados
---

## MySQL

---

# ▶️ Como iniciar o projeto

## Subir containers

```bash
docker compose -f alcorp-contabil.yml up -d
```

---

## Derrubar containers

```bash
docker compose -f alcorp-contabil.yml down
```

---

## Rebuildar containers

```bash
docker compose -f alcorp-contabil.yml up -d --build
```

---

# 📦 Instalação Front-end

## Inicializar package.json

```bash
npm init -y
```

---

## Instalar Bootstrap 4 local

```bash
npm install bootstrap@4.6.2
```

---

## Instalar FontAwesome local

```bash
npm install @fortawesome/fontawesome-free
```

---

## Instalar dependências JS

```bash
npm install jquery popper.js
```

---

# 🛠 Ferramentas de Build

## Instalar SCSS e otimização

```bash
npm install --save-dev sass
npm install --save-dev postcss autoprefixer cssnano
npm install --save-dev terser
```

---

# 📌 Estratégia do Projeto

## Estrutura modular

O projeto foi desenvolvido para evitar:

* functions.php gigante
* excesso de plugins
* dependência de page builders
* problemas de performance
* dificuldade de manutenção

---

## Organização do código

Toda lógica do projeto será separada em módulos:

```txt
inc/
```

Isso facilita:

* manutenção
* reaproveitamento
* debug
* escalabilidade
* organização

---

# ⚡ Performance

O projeto será otimizado para atingir:

* 90+ no Google PageSpeed
* carregamento rápido
* baixo CLS
* SEO técnico otimizado
* mobile performance

---

## Estratégias utilizadas

* Bootstrap local
* FontAwesome local
* Lazy load
* WebP
* CSS modular
* JS modular
* Minificação
* Defer scripts
* Preload hero image
* Preload fonts
* Font-display swap

---

# 🔍 SEO

O projeto será preparado para:

* SEO técnico
* Open Graph
* JSON-LD
* Schema.org
* AccountingService
* LocalBusiness
* Sitemap
* Breadcrumbs
* Meta descriptions
* URLs amigáveis

---

# 🔐 LGPD

O projeto terá:

* Popup de consentimento
* Registro de aceite
* Controle newsletter
* Controle formulários
* Não duplicação de dados
* Política de privacidade
* Controle de armazenamento

---

# 📰 Newsletter

A newsletter será:

* armazenada no banco
* validada
* sem duplicidade
* preparada para envio automático mensal
* integrada ao WP-Cron

---

# 📬 Formulários

Os formulários terão:

* validação
* máscara
* nonce WordPress
* honeypot antispam
* envio por wp_mail()
* armazenamento em banco

---

# 🖼 Sistema de Imagens

O projeto trabalhará com:

* imagem desktop
* imagem tablet
* imagem mobile
* crop automático
* otimização WebP

---

# 📌 Plugins Permitidos

O projeto evitará plugins.

Plugins permitidos:

* Site Kit by Google
* Plugin de atualização/manutenção

Todo restante será desenvolvido diretamente no tema.

---

# 🎯 Meta Final

Construir um tema WordPress:

* premium
* escalável
* rápido
* seguro
* modular
* SEO friendly
* preparado para crescimento
* profissional
