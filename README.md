# Radar

**🇧🇷 Português** · [🇺🇸 English](#-english)

> Encontre comércios sem site na sua cidade, gere o site com IA e publique em um link.

**Site:** https://radar.mydevhub.club

![Hero 3D do Radar: mapa do Brasil sobre um radar](assets/hero-3d.gif)

Este repositório é a vitrine do projeto. O código-fonte do produto fica em um repositório privado.

## O que é

Muitos comércios de bairro ainda não têm site: barbearias, pet shops, padarias, estúdios. Quem faz sites perde horas procurando esses comércios um a um e montando uma proposta do zero.

O Radar junta as duas pontas. Ele mostra quem ainda não tem site em uma cidade, monta um site pronto para o comércio e publica em um link, para o profissional mostrar ao dono e cobrar uma mensalidade.

O produto está em acesso antecipado. Hoje estão no ar a landing, a lista de espera, o cadastro e o painel inicial.

## Telas

**Computador**

![Landing no computador](assets/pc-hero.jpg)
![Exemplos de sites gerados](assets/pc-exemplos.jpg)
![Criar conta](assets/pc-criar-conta.jpg)
![Painel](assets/pc-app.jpg)

**Celular**

![Telas no celular](assets/celular.jpg)

## Stack

| Camada | Tecnologia |
| --- | --- |
| Interface | React, Vite |
| 3D e animação | Three.js (shaders próprios), GSAP, Lenis |
| Login e banco | Firebase Authentication, Cloud Firestore |
| Entrega e proteção | Cloudflare Pages, Turnstile, WAF |
| Servidor | Node.js em VPS, atrás de Cloudflare Tunnel |

## Arquitetura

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
- O banco recusa por padrão: cada pessoa só lê e edita o próprio perfil.
- A API não abre porta para a internet. Ela só é alcançada pelo túnel do Cloudflare.

## Desafios técnicos

**Tela preta no iPhone (perda de contexto do WebGL).** O Safari do iOS pode derrubar o contexto WebGL quando falta memória, e a página ficava preta. A solução: uma imagem estática ocupa o lugar do 3D até a cena provar que desenhou quadros de verdade (os pixels são lidos e conferidos). Se o contexto cai, a imagem volta na hora e a cena é recriada em modo leve. Se cair de novo, fica só a imagem. A tela nunca fica preta.

**60 fps no celular sem perder nitidez.** O custo foi cortado onde o olho não percebe: brilho calculado em meia resolução, texturas menores, menos partículas e antisserrilhamento mais leve. A resolução do que é nítido (linhas e bordas) foi mantida. Um regulador mede o tempo dos quadros e reduz a carga sozinho em aparelhos mais fracos.

**Carregamento rápido com 3D sob demanda.** O texto e os botões aparecem primeiro, direto do HTML e do CSS. A biblioteca 3D só é baixada depois da primeira pintura, e as fotos dos exemplos só quando a seção entra na tela. Quem prefere menos movimento recebe a versão estática.

**Segurança em camadas.** Cloudflare na frente (WAF, limite de pedidos, Turnstile nos formulários), regras do Firestore testadas em emulador, Content-Security-Policy restrita com scripts liberados por hash, chaves públicas restritas por domínio e servidor acessível só por túnel.

## Sobre mim

**João Pedro Félix**, desenvolvedor, Itumbiara-GO.
Contato: joaopedrofelix.dev@gmail.com

---

## 🇺🇸 English

> Find local businesses with no website, generate the site with AI and publish it on a link.

**Live site:** https://radar.mydevhub.club

This repository is a showcase. The product source code lives in a private repository.

### What it is

Many neighbourhood businesses still have no website: barbershops, pet shops, bakeries, studios. People who build websites lose hours hunting for those businesses one by one and writing each proposal from scratch.

Radar connects both ends. It shows which businesses in a city have no website, builds a ready-made site for each one and publishes it on a link, so the professional can show it to the owner and charge a monthly fee.

The product is in early access. The landing page, waitlist, sign-up and first dashboard are live today.

### Stack

| Layer | Technology |
| --- | --- |
| Interface | React, Vite |
| 3D and motion | Three.js (custom shaders), GSAP, Lenis |
| Auth and database | Firebase Authentication, Cloud Firestore |
| Delivery and protection | Cloudflare Pages, Turnstile, WAF |
| Server | Node.js on a VPS, behind Cloudflare Tunnel |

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
- The database denies by default: each person can only read and edit their own profile.
- The API exposes no port to the internet. It is reachable only through the Cloudflare tunnel.

### Technical challenges

**Black screen on iPhone (WebGL context loss).** iOS Safari can drop the WebGL context under memory pressure, which left the page black. The fix: a static image holds the place of the 3D scene until the scene proves it has drawn real frames (pixels are read back and checked). If the context is lost, the image returns instantly and the scene is rebuilt in a lighter mode. If it fails again, the image stays. The screen is never black.

**60 fps on mobile without losing sharpness.** Cost was cut where the eye does not notice: bloom at half resolution, smaller textures, fewer particles and lighter antialiasing. The resolution of what must look sharp (lines and edges) was kept. A governor measures frame time and lowers the load by itself on weaker devices.

**Fast load with on-demand 3D.** Text and buttons paint first, straight from HTML and CSS. The 3D library is fetched only after first paint, and the example photos only when their section scrolls into view. Visitors who prefer reduced motion get the static version.

**Layered security.** Cloudflare in front (WAF, rate limiting, Turnstile on forms), Firestore rules tested in the emulator, a strict Content-Security-Policy with hash-allowed scripts, public keys restricted by domain and a server reachable only through a tunnel.

### About me

**João Pedro Félix**, developer, Itumbiara-GO, Brazil.
Contact: joaopedrofelix.dev@gmail.com

---

© João Pedro Félix. Todos os direitos reservados. As imagens deste repositório mostram comércios fictícios.
