# 💻 Antonio Marcos Patricio Castro — Portfólio Profissional

> **Desenvolvedor de Software Back-end & Automação com IA**  
> 📍 São Luís - MA, Brasil | ✉️ antonio.m.fg38@outlook.com  
> 🔗 [Portfólio Online](https://tonympcastro.github.io/site/) | [LinkedIn](https://www.linkedin.com/in/antonio-marcos-patricio-castro-2bb1a5196) | [GitHub](https://github.com/TonyMPCastro)

---

## 📝 Resumo Profissional

Desenvolvedor de Software focado no **Back-end**, com sólida experiência na criação de APIs RESTful escaláveis, arquitetura de sistemas corporativos/GovTech e automação de processos empresariais. Destaco-me pelo uso estratégico de ferramentas **low-code (n8n, MadBuilder, Adianti Framework)** e **Inteligência Artificial Generativa (ChatGPT & Claude)** integradas às regras de negócio, acelerando entregas e elevando a confiabilidade do código.

---

## 🚀 Cases em Destaque (Portfólio Híbrido)

O portfólio combina **cases de arquitetura proprietária/acadêmica** com **repositórios públicos do GitHub** consumidos dinamicamente:

| Case / Projeto | Categoria | Stack Principal | Destaques |
|---|---|---|---|
| **Ecossistema GovTech: Transparência Pública, Assinatura Digital & NFS-e** | SaaS & GovTech | PHP, Adianti Framework, PostgreSQL, MySQL, Docker, REST API | Adequação fiscal IBS/CBS, validação criptográfica e alta disponibilidade |
| **Plataforma Full-Stack Monorepo: Eventos, Pagamentos & Mensageria Cloud API** | Web & Mobile | Next.js, TypeScript, React Native, Prisma ORM, PostgreSQL, Turborepo | Checkout automatizado, Webhooks em tempo real e app Web + Mobile |
| **Framework de Benchmark para Metaheurísticas Bio-Inspiradas (IEEE CEC)** | IoT & Pesquisa (UFMA) | Python, NumPy, SciPy, Matplotlib | Avaliação estatística automatizada e curvas de convergência para pesquisa científica |
| **Automação Inteligente & Monitoramento de Climatização via IoT** | IoT & Pesquisa (UFMA) | ESP32, C/C++, MQTT, Node-RED, Docker | Telemetria em tempo real com sensores DHT22/PIR e broker Mosquitto containerizado |

---

## 🛠️ Competências & Tecnologias

| Categoria | Tecnologias / Ferramentas |
|---|---|
| **Linguagens** | PHP, TypeScript / JavaScript, Python, Go, Java, C/C++ (ESP32), SQL (PostgreSQL / MySQL) |
| **Frameworks & Ferramentas** | Next.js, React Native, Node.js, Prisma ORM, Laravel, Django, Docker, Turborepo, Git |
| **Low-Code, RAD & IoT** | n8n (Automações), MadBuilder, Adianti Framework, Scriptcase, MQTT, Node-RED |
| **Inteligência Artificial** | Prompt Engineering, OpenAI / ChatGPT API, Anthropic Claude API, GitHub Copilot, Cursor, Otimização & Metaheurísticas |

---

## 💼 Experiência Profissional

### 🔷 **i9web** *(Ago/2022 – Atual)*
*Desenvolvedor de Software (Back-end) | São Luís – MA*
- Desenvolvimento de APIs RESTful e manutenção de sistemas utilizando **PHP** e os frameworks **MadBuilder** e **Adianti**.
- Arquitetura e criação de fluxos complexos de automação com **n8n** para setores de cobrança, gestão de processos tributários e disparo em massa de mensagens.
- Integração de soluções baseadas em **IA Generativa (ChatGPT e Claude)** diretamente nas regras de negócio para triagem e análise avançada de dados.

### 🔷 **Titan Software** *(Jun/2022 – Dez/2022)*
*Desenvolvedor Back-end | Remoto (Barueri – SP)*
- Desenvolvimento de módulos essenciais para sistemas de gestão empresarial (ERP), especializados na gestão financeira e emissão de Notas Fiscais.
- Codificação ágil utilizando **PHP (Laravel)** e **Node.js**, garantindo a estabilidade e segurança transacional do sistema.

### 🔷 **Pizza Hut** *(Jun/2021 – Out/2021)*
*Técnico Analista de Sistemas (Estágio) | São Luís – MA*
- Prestação de suporte técnico estruturado de níveis 1 e 2.
- Gestão de servidores locais e configuração de arquitetura de rede para a comunicação dos terminais da loja.

### 🔷 **Instituto Federal do Maranhão (IFMA)** *(Fev/2019 – Jul/2019)*
*Técnico em Desenvolvimento de Sistemas (Estágio) | Viana – MA*
- Desenvolvimento integral de um sistema *in-house* robusto para a gestão da biblioteca estudantil da instituição.
- Implementação de módulos para controle rigoroso do acervo, empréstimos, devoluções e alertas automáticos de multas/dívidas.

---

## 🎓 Formação Acadêmica

- **Engenharia da Computação** — *Universidade Federal do Maranhão (UFMA)* *(Em Andamento)*
- **Bacharelado em Ciência e Tecnologia** — *Universidade Federal do Maranhão (UFMA)* *(Concluído em Jul/2026)*
- **Técnico em Desenvolvimento de Sistemas** — *Instituto Federal do Maranhão (IFMA)* *(Concluído em Jul/2019 — 1020h)*

---

## 🏗️ Arquitetura e Engenharia do Portfólio

Este projeto foi construído com foco em **Performance (Core Web Vitals)**, **SEO Técnico** e **Acessibilidade (a11y)** para hospedagem estática no GitHub Pages:

- **Design System Glassmorphism:** Estilização customizada em `css/modern-style.css` com suporte responsivo em grid de 4 colunas no desktop.
- **Consumo Inteligente da API do GitHub:** O módulo `services/githubService.js` busca os repositórios públicos mais recentes de `@TonyMPCastro` com cache em `localStorage` (TTL de 1 hora) e fallback resiliente contra *Rate Limit*.
- **SEO Técnico & Rich Snippets:** Metadados completos no `<head>`, Open Graph (`assets/og-banner.png` 1200x630), Twitter Card, dados estruturados **Schema.org (`JSON-LD`)**, além de `robots.txt`, `sitemap.xml` e tratamento de rota `404.html`.
- **UX & Acessibilidade:** Botão de cópia rápida de e-mail via Clipboard API com feedback visual (`aria-live="polite"`), atributos `fetchpriority="high"` e dimensões explícitas contra *Cumulative Layout Shift (CLS)*.

### 📂 Estrutura de Diretórios

```text
site/
├── assets/
│   └── og-banner.png          # Imagem Open Graph (1200x630) para compartilhamento social
├── css/
│   └── modern-style.css       # Design System Dark Tech Glassmorphism e Media Queries
├── data/
│   └── featuredCases.js       # Base de dados dos Cases em Destaque (GovTech, SaaS, Pesquisa e IoT)
├── images/
│   ├── favicon.ico
│   └── perfil.jpg             # Foto de perfil otimizada
├── js/
│   └── modern-main.js         # Inicialização de UI, filtros de cases, animações e integração GitHub
├── services/
│   └── githubService.js       # Cliente da API do GitHub com cache em localStorage (TTL 1h)
├── 404.html                   # Página de fallback para rotas inexistentes no GitHub Pages
├── index.html                 # Página principal com SEO Técnico, Open Graph e JSON-LD
├── robots.txt                 # Diretivas de rastreamento para motores de busca
└── sitemap.xml                # Mapa de URLs para indexação no Google Search Console
```

---

## ⚙️ Como Executar o Projeto Localmente

Como o projeto utiliza **ES Modules** (`<script type="module">`), recomenda-se servi-lo através de um servidor HTTP local:

1. Clone o repositório:
   ```bash
   git clone https://github.com/TonyMPCastro/site.git
   cd site
   ```

2. Inicie um servidor HTTP local (escolha uma das opções):
   - **Com Python 3:**
     ```bash
     python -m http.server 8000
     ```
   - **Com Node.js (`npx serve`):**
     ```bash
     npx serve .
     ```
   - **No VS Code:** Utilize a extensão **Live Server** clicando em *"Go Live"* no arquivo `index.html`.

3. Acesse no navegador:
   ```text
   http://localhost:8000
   ```

---

## 📬 Contato

- **E-mail:** antonio.m.fg38@outlook.com
- **LinkedIn:** [linkedin.com/in/antonio-marcos-patricio-castro-2bb1a5196](https://www.linkedin.com/in/antonio-marcos-patricio-castro-2bb1a5196)
- **GitHub:** [github.com/TonyMPCastro](https://github.com/TonyMPCastro)
- **Portfólio:** [tonympcastro.github.io/site](https://tonympcastro.github.io/site/)
