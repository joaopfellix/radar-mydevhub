# Radar

**[Português](#português) · [English](#english)**

![Hero 3D do Radar: mapa do Brasil sobre um radar](assets/hero-3d.gif)

---

## Português

**Encontre comércios sem site, gere o site com IA e publique em um link.**

O Radar é uma plataforma SaaS que ajuda pequenos negócios a saírem do "só Google" e terem o próprio site profissional, gerado com inteligência artificial e publicado em minutos. Feito para quem quer montar um negócio de criação de sites com renda recorrente, sem precisar programar.

🔗 **No ar:** https://radar.mydevhub.club

> Este repositório é a vitrine do projeto. O código-fonte do produto fica em um repositório privado.

### O que a plataforma faz
- Gera o site pronto com IA, adaptado ao tipo de comércio (barbearia, ótica, lanchonete e outros).
- Publica em um link, com domínio próprio ou subdomínio e SSL automático.
- Cobrança automática recorrente por Pix, com fatura e corte/religamento automático.
- Painel de acesso do cliente (white-label): o dono do comércio edita textos, fotos, preços e horários do próprio site.
- SEO automático em cada site: dados estruturados (LocalBusiness), sitemap e páginas prontas para o Google.

### Capturas de tela

> Todas as telas usam dados de exemplo. O "Café Aurora" é um negócio fictício criado só para esta demonstração.

**Página inicial**

![Página inicial do Radar no computador](assets/landing-pc.jpg)

<img src="assets/landing-celular.jpg" alt="Página inicial do Radar no celular" width="300">

**Site gerado pela IA: Café Aurora, no computador e no celular**

![Site do Café Aurora no computador e no celular](assets/cafe-aurora-pc-celular.jpg)

<details>
<summary>Ver a página inteira</summary>

![Página completa do site do Café Aurora](assets/cafe-aurora-pagina.jpg)

</details>

**Painel de acesso do cliente (white-label)**

![Painel do cliente: edição do site com prévia ao vivo](assets/painel-cliente.jpg)

![Entrada do painel do cliente com código por e-mail, sem senha](assets/painel-cliente-entrar.jpg)

**Como o site aparece no Google e no WhatsApp**

![Prévia do site no Google e no WhatsApp](assets/seo-google-whatsapp.jpg)

### Destaques de engenharia
- **Isolamento de dados no servidor:** cada cliente acessa apenas o próprio site; permissões validadas no backend.
- **Autenticação sem senha** no painel do cliente, por código de uso único, com limite de tentativas e expiração.
- **Cobrança recorrente** com gateway de pagamento (Pix), fatura única por cliente e religamento automático.
- **Geração de sites com IA** com pré-renderização, para carregarem prontos e serem lidos pelo Google.
- **White-label:** cada site e painel leva a marca do revendedor, não a da plataforma.

### Tecnologias
- **Front-end:** React, Vite, Three.js
- **Back-end:** Node.js
- **Banco de dados e autenticação:** Firebase (Authentication e Cloud Firestore)
- **Pagamentos:** Pix (gateway Asaas)
- **Infraestrutura:** Cloudflare (Pages, Workers, SSL)

### Arquitetura

```mermaid
flowchart LR
  U[Visitante] --> CF[Cloudflare<br/>WAF · Turnstile · HTTPS]
  CF --> P[Cloudflare Pages<br/>landing + telas de conta]
  P -->|login| A[Firebase Auth]
  P -->|dados, com Security Rules| F[(Cloud Firestore)]
  P -->|token do usuário| T[Cloudflare Tunnel]
  T --> API[API Node na VPS]
  API -->|confere o token| A
  API --> F
```

- O navegador só recebe chaves públicas. Tudo que é secreto fica no servidor.
- O banco recusa por padrão: cada pessoa só lê e edita o que é dela.
- A API não abre porta para a internet. Ela só é alcançada pelo túnel do Cloudflare.

---

## English

**Find local businesses without a website, generate the site with AI, and publish it in one link.**

Radar is a SaaS platform that helps small businesses move beyond "just Google" and get their own professional website, generated with AI and published in minutes. Built for anyone who wants to start a website-creation business with recurring revenue, without needing to code.

🔗 **Live:** https://radar.mydevhub.club

> This repository is the project showcase. The product source code lives in a private repository.

### What it does
- Generates a ready-made site with AI, tailored to the type of business (barbershop, optical store, diner, and more).
- Publishes it to a link, with a custom domain or subdomain and automatic SSL.
- Automated recurring billing via Pix, with invoicing and automatic suspend/resume.
- Client access panel (white-label): the business owner edits text, photos, prices, and hours of their own site.
- Automatic SEO on every site: structured data (LocalBusiness), sitemap, and pages ready for Google.

### Screenshots

> All screens use sample data. "Café Aurora" is a fictional business created only for this demo.

**Landing page**

![Radar landing page on desktop](assets/landing-pc.jpg)

<img src="assets/landing-celular.jpg" alt="Radar landing page on mobile" width="300">

**AI-generated site: Café Aurora, on desktop and mobile**

![Café Aurora site on desktop and mobile](assets/cafe-aurora-pc-celular.jpg)

<details>
<summary>See the full page</summary>

![Full page of the Café Aurora site](assets/cafe-aurora-pagina.jpg)

</details>

**Client access panel (white-label)**

![Client panel: editing the site with a live preview](assets/painel-cliente.jpg)

![Client panel sign-in with an e-mailed code, no password](assets/painel-cliente-entrar.jpg)

**How the site shows up on Google and WhatsApp**

![Site preview on Google and WhatsApp](assets/seo-google-whatsapp.jpg)

### Engineering highlights
- **Server-side data isolation:** each client can only access their own site; permissions validated on the backend.
- **Passwordless authentication** in the client panel via one-time code, with attempt limits and expiration.
- **Recurring billing** with a payment gateway (Pix), one invoice per client, and automatic resume.
- **AI site generation** with pre-rendering, so pages load ready and are readable by Google.
- **White-label:** each site and panel carries the reseller's brand, not the platform's.

### Tech stack
- **Front-end:** React, Vite, Three.js
- **Back-end:** Node.js
- **Database & auth:** Firebase (Authentication and Cloud Firestore)
- **Payments:** Pix (Asaas gateway)
- **Infrastructure:** Cloudflare (Pages, Workers, SSL)

### Architecture

```mermaid
flowchart LR
  U[Visitor] --> CF[Cloudflare<br/>WAF · Turnstile · HTTPS]
  CF --> P[Cloudflare Pages<br/>landing + account screens]
  P -->|sign-in| A[Firebase Auth]
  P -->|data, behind Security Rules| F[(Cloud Firestore)]
  P -->|user token| T[Cloudflare Tunnel]
  T --> API[Node API on the VPS]
  API -->|verifies the token| A
  API --> F
```

- The browser only ever receives public keys. Anything secret stays on the server.
- The database denies by default: each person can only read and edit their own data.
- The API opens no port to the internet. It is reachable only through the Cloudflare tunnel.

---

## Autor / Author
Desenvolvido por / Built by **João Pedro Félix**, desenvolvedor web / web developer.
🌐 https://mydevhub.club
