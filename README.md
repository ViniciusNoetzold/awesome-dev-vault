<div align="center">

# ⚡ Awesome Dev Vault

**A curated collection of the best tools, libraries, resources, and skills for modern developers, designers, and security researchers.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg?style=flat-square)](https://github.com/ViniciusNoetzold/awesome-dev-vault/graphs/commit-activity)

[Visão Geral](#-visão-geral) • [Categorias](#-categorias) • [Como Contribuir](#-como-contribuir) • [Planejamento do Projeto](docs/PLANNING.md)

</div>

---

## 📌 Visão Geral

O **Awesome Dev Vault** é um repositório centralizado, curado a dedo e mantido pela comunidade com o objetivo de reunir o que há de mais poderoso no ecossistema de software: ferramentas de segurança, frameworks modernos de web design, utilitários para turbinar o fluxo de desenvolvimento, guias de skills/carreira e referências para as principais linguagens de programação.

---

## 📑 Categorias

- [🛡️ Segurança & AppSec](#️-segurança--appsec)
  - [SAST, DAST & Secret Scanning](#sast-dast--secret-scanning)
  - [Pentesting & Network Tools](#pentesting--network-tools)
  - [OSINT & Recon](#osint--recon)
  - [Segurança Web & Cheatsheets](#segurança-web--cheatsheets)
- [🎨 Web Design & UI/UX](#-web-design--uiux)
  - [Design Systems & Componentes](#design-systems--componentes)
  - [Ícones, Vetores & Ilustrações](#ícones-vetores--ilustrações)
  - [Cores, Gradientes & Paletas](#cores-gradientes--paletas)
  - [Tipografia & Animações](#tipografia--animações)
  - [Inspiração & Mockups](#inspiração--mockups)
- [🛠️ Desenvolvimento & Ferramentas Dev](#️-desenvolvimento--ferramentas-dev)
  - [Terminal, Shell & Multiplexers](#terminal-shell--multiplexers)
  - [Utilitários CLI de Alta Performance](#utilitários-cli-de-alta-performance)
  - [API Clients, Testes & Mocks](#api-clients-testes--mocks)
  - [Docker, Containers & Ambientes](#docker-containers--ambientes)
  - [Git, Produtividade & CI/CD](#git-produtividade--cicd)
- [🧠 Skills, Carreira & AI Agents](#-skills-carreira--ai-agents)
  - [Roadmaps & Carreira](#roadmaps--carreira)
  - [Cheatsheets & Documentação Instantânea](#cheatsheets--documentação-instantânea)
  - [AI Coding, Prompts & Agent Skills](#ai-coding-prompts--agent-skills)
  - [Arquitetura de Software & System Design](#arquitetura-de-software--system-design)
- [💻 Linguagens & Ecossistemas](#-linguagens--ecossistemas)
  - [TypeScript & JavaScript](#typescript--javascript)
  - [Python](#python)
  - [Rust](#rust)
  - [Go (Golang)](#go-golang)
  - [C & C++](#c--c)

---

## 🛡️ Segurança & AppSec

### SAST, DAST & Secret Scanning
- [Trivy](https://github.com/aquasecurity/trivy) - Scanner abrangente para vulnerabilidades em imagens Docker, sistemas de arquivos, repositórios git e configurações IaC.
- [Semgrep](https://github.com/semgrep/semgrep) - Scanner SAST estático rápido e extensível para encontrar bugs e aplicar padrões de código seguro.
- [Gitleaks](https://github.com/gitleaks/gitleaks) - Auditor e detector de segredos (chaves de API, senhas, tokens) em repositórios Git em tempo real.
- [OWASP ZAP](https://github.com/zaproxy/zaproxy) - A ferramenta open-source mais popular do mundo para testes dinâmicos de segurança (DAST) em aplicações web.
- [TruffleHog](https://github.com/trufflesecurity/trufflehog) - Busca por segredos vazados no histórico de commits do git, S3 buckets e logs.

### Pentesting & Network Tools
- [Nmap](https://nmap.org/) - O padrão da indústria em varredura de rede, descoberta de portas e auditoria de vulnerabilidades de infraestrutura.
- [Burp Suite Community](https://portswigger.net/burp/communitydownload) - Conjunto essencial de ferramentas para auditoria e teste de invasão em aplicações web.
- [Gobuster](https://github.com/OJ/gobuster) - Ferramenta de alta performance escrita em Go para brute-force de URIs, diretórios, DNS subdomínios e vhosts.
- [Metasploit Framework](https://github.com/rapid7/metasploit-framework) - Plataforma de ponta para testes de penetração e desenvolvimento de exploits.
- [Wireshark](https://www.wireshark.org/) - Analisador e interceptador de protocolos de rede mundialmente consagrado.

### OSINT & Recon
- [theHarvester](https://github.com/laramies/theHarvester) - Coleta pública de emails, subdomínios, nomes de funcionários, portas e banners usando fontes abertas.
- [Sherlock](https://github.com/sherlock-project/sherlock) - Caça e rastreamento de contas em centenas de redes sociais pelo mesmo nome de usuário.
- [Amass](https://github.com/owasp-amass/amass) - Mapeamento detalhado e ataque de superfície externa de redes e domínios da OWASP.
- [Spiderfoot](https://github.com/smicallef/spiderfoot) - Ferramenta de automação OSINT para coletar inteligência sobre IPs, domínios e identidades.

### Segurança Web & Cheatsheets
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) - Guias práticos e objetivos de implementação defensiva para desenvolvedores.
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) - O maior catálogo de payloads, bypasses e técnicas para pentest de aplicações web.
- [SecLists](https://github.com/danielmiessler/SecLists) - Coleção definitiva de wordlists para nomes de usuários, senhas, URLs, payloads de fuzzing e web shells.

---

## 🎨 Web Design & UI/UX

### Design Systems & Componentes
- [shadcn/ui](https://ui.shadcn.com/) - Componentes lindamente projetados, acessíveis e customizáveis que você copia e cola diretamente no seu código.
- [Tailwind CSS](https://tailwindcss.com/) - Framework CSS utility-first que acelerou o desenvolvimento de interfaces no mundo inteiro.
- [Radix UI](https://www.radix-ui.com/) - Primitivas de UI sem estilo (headless), focadas em acessibilidade total para React.
- [Aceternity UI](https://ui.aceternity.com/) - Componentes ultra-modernos com efeitos visuais sofisticados e animações de ponta.
- [Mantine](https://mantine.dev/) - Biblioteca React completa com mais de 100 componentes flexíveis e dezenas de hooks.

### Ícones, Vetores & Ilustrações
- [Lucide Icons](https://lucide.dev/) - Ícones SVG simples, modernos e consistentes (fork comunitário ativamente mantido do Feather Icons).
- [Tabler Icons](https://tabler.io/icons) - Mais de 5.000 ícones vetoriais personalizáveis para web e apps.
- [unDraw](https://undraw.co/) - Ilustrações SVG abertas, modernas e com seleção dinâmica da cor primária.
- [SVG Repo](https://www.svgrepo.com/) - Mais de 500.000 vetores e ícones SVG gratuitos com licença aberta.

### Cores, Gradientes & Paletas
- [Coolors](https://coolors.co/) - Gerador super rápido de paletas de cores harmônicas com suporte a contraste WCAG.
- [Realtime Colors](https://www.realtimecolors.com/) - Visualize paletas de cores aplicadas em um template de site real antes de codar.
- [Hypercolor](https://hypercolor.dev/) - Coleção com curadoria dos gradientes mais elegantes para Tailwind CSS.
- [Adobe Color](https://color.adobe.com/) - Criação de rodas de cores e regras cromáticas profissionais.

### Tipografia & Animações
- [Fontshare](https://www.fontshare.com/) - Serviço de fontes gratuitas de alta qualidade mantido pela Indian Type Foundry.
- [Framer Motion](https://www.framer.com/motion/) - A biblioteca definitiva de animação declarativa para React.
- [AutoAnimate](https://auto-animate.formkit.com/) - Adicione animações suaves em listas e elementos com apenas uma única linha de código.
- [LottieFiles](https://lottiefiles.com/) - Biblioteca massiva de animações vetoriais leves baseadas em JSON.

### Inspiração & Mockups
- [Mobbin](https://mobbin.com/) - Maior biblioteca de fluxos de telas reais de apps iOS, Android e Web do mercado.
- [Dribbble](https://dribbble.com/) & [Behance](https://www.behance.net/) - Redes consagradas para inspiração visual e tendências visuais.
- [SaaS Interface](https://saasinterface.com/) - Galeria selecionada com exemplos de UI/UX de produtos SaaS de sucesso.

---

## 🛠️ Desenvolvimento & Ferramentas Dev

### Terminal, Shell & Multiplexers
- [Starship](https://starship.rs/) - Prompt minimalista, extremamente veloz e altamente customizável para qualquer shell.
- [Zellij](https://zellij.dev/) - Multiplexer de terminal moderno com abas, painéis e layout em Rust (alternativa moderna ao tmux).
- [Ghostty](https://ghostty.org/) - Emulador de terminal acelerado por GPU rápido, nativo e repleto de recursos.
- [WezTerm](https://wezfurlong.org/wezterm/) - Terminal cross-platform com aceleração de GPU e configuração poderosa via Lua.

### Utilitários CLI de Alta Performance
- [fzf](https://github.com/junegunn/fzf) - Localizador difuso (fuzzy finder) interativo para linha de comando indispensável.
- [ripgrep (rg)](https://github.com/BurntSushi/ripgrep) - A ferramenta de busca de texto mais rápida do planeta, respeitando automaticamente `.gitignore`.
- [bat](https://github.com/sharkdp/bat) - Clone moderno do `cat` com syntax highlighting e integração nativa com git.
- [eza](https://github.com/eza-community/eza) - Substituto moderno e colorido para o comando `ls`.
- [fd](https://github.com/sharkdp/fd) - Alternativa simples, rápida e intuitiva ao comando `find`.

### API Clients, Testes & Mocks
- [Bruno](https://github.com/usebruno/bruno) - Cliente de API open-source, ágil e git-friendly (salva requisições diretamente em pastas no repo).
- [Hoppscotch](https://hoppscotch.com/) - Suíte open-source para desenvolvimento de APIs na web (alternativa leve ao Postman).
- [Mockoon](https://mockoon.com/) - A maneira mais fácil e rápida de criar servidores mock locais de API REST.
- [HTTPie](https://httpie.io/) - Cliente HTTP moderno de linha de comando com saída formatada e intuitiva.

### Docker, Containers & Ambientes
- [Lazydocker](https://github.com/jesseduffield/lazydocker) - Interface TUI completa para gerenciar Docker e Docker Compose via terminal.
- [Portainer](https://www.portainer.io/) - Painel web intuitivo para orquestração de Docker, Swarm e Kubernetes.
- [Podman](https://podman.io/) - Motor de containers daemonless e rootless (compatível 100% com a CLI do Docker).

### Git, Produtividade & CI/CD
- [Lazygit](https://github.com/jesseduffield/lazygit) - Interface de terminal simples e veloz para comandos Git que transforma o seu fluxo de trabalho.
- [Act](https://github.com/nektos/act) - Execute e teste suas GitHub Actions localmente em containers Docker antes de subir o commit.
- [Conventional Commits](https://www.conventionalcommits.org/) - Especificação formal e padronizada para mensagens de commit legíveis por humanos e máquinas.
- [Zipline](https://zipline.fast) - Executa jobs do GitHub Actions em máquinas Linux de 2 a 64 vCPUs.

---

## 🧠 Skills, Carreira & AI Agents

### Roadmaps & Carreira
- [roadmap.sh](https://roadmap.sh/) - Guias visuais e interativos com caminhos de aprendizado para Backend, Frontend, DevOps, IA, Segurança e mais.
- [Developer Roadmaps (GitHub)](https://github.com/kamranahmedse/developer-roadmap) - O repositório oficial por trás do roadmap.sh com discussões comunitárias.

### Cheatsheets & Documentação Instantânea
- [DevDocs](https://devdocs.io/) - Interface unificada e rápida com documentações de centenas de linguagens e bibliotecas com busca offline.
- [OverAPI](https://overapi.com/) - Coleção consolidada de cheatsheets para quase todas as tecnologias modernas.
- [tldr-pages](https://github.com/tldr-pages/tldr) - Páginas de manual comunitárias simplificadas com exemplos práticos do dia a dia.

### AI Coding, Prompts & Agent Skills
- [System Prompts & AI Coding Rules](https://github.com/anthropics/anthropic-quickstarts) - Repositório oficial com exemplos de prompts estruturados e agents.
- [Cursor Directory](https://cursor.directory/) - Melhores regras e prompts (`.cursorrules`) para programar com inteligência artificial.
- [Awesome Prompt Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering) - Coletânea com os melhores papers, técnicas e guias para engenharia de prompt.

### Arquitetura de Software & System Design
- [The System Design Primer](https://github.com/donnemartin/system-design-primer) - O guia mais famoso do GitHub para aprender a projetar sistemas em larga escala.
- [Cloud Design Patterns (Microsoft)](https://learn.microsoft.com/en-us/azure/architecture/patterns/) - Padrões essenciais para confiabilidade, escalabilidade e segurança na nuvem.
- [Patterns.dev](https://www.patterns.dev/) - Livro aberto e gratuito com padrões de arquitetura e design para aplicações modernas com JavaScript e React.

---

## 💻 Linguagens & Ecossistemas

### TypeScript & JavaScript
- [Bun](https://bun.sh/) - Runtime all-in-one ultra veloz para JavaScript e TypeScript com bundler, test runner e gerenciador de pacotes nativos.
- [Zod](https://zod.dev/) - Validação e inferência estática de esquemas TypeScript com foco total em DX (experiência do desenvolvedor).
- [TanStack Suite](https://tanstack.com/) - Ferramentas headless poderosas para Query, Table, Form e Router em React, Vue e Svelte.
- [Fastify](https://fastify.dev/) - Framework backend para Node.js com foco em extrema velocidade e baixo overhead.

### Python
- [uv](https://github.com/astral-sh/uv) - Gerenciador de pacotes e projetos Python extremamente rápido escrito em Rust (substituto moderno do pip/pip-tools).
- [FastAPI](https://fastapi.tiangolo.com/) - Framework web de alta performance para construção de APIs com tipagem padrão do Python e geração automática de OpenAPI.
- [Pydantic](https://docs.pydantic.dev/) - Validação de dados e gerenciamento de configurações baseado em type hints de alto rendimento.
- [Polars](https://pola.rs/) - Biblioteca de DataFrames ultra veloz com execução paralela multithread e engine otimizada em Rust.
- [Rich](https://github.com/Textualize/rich) - Biblioteca para estilização rica, tabelas, progress bars e formatação profissional no terminal.

### Rust
- [Axum](https://github.com/tokio-rs/axum) - Framework web ergonômico, modular e robusto construído sobre o ecossistema Tokio e Tower.
- [Tokio](https://tokio.rs/) - Plataforma assíncrona de eventos baseada em runtime de ponta para Rust.
- [Clap](https://github.com/clap-rs/clap) - O parser de argumentos e linha de comando mais completo e robusto para Rust.
- [Serde](https://serde.rs/) - Framework de alta performance para serialização e desserialização eficiente de dados genéricos.

### Go (Golang)
- [Gin Web Framework](https://github.com/gin-gonic/gin) - Framework HTTP de alto rendimento com roteador baseado em Radix Tree.
- [Cobra](https://github.com/spf13/cobra) - Biblioteca usada pelo Kubernetes, Hugo e GitHub CLI para construir aplicações CLI modernas.
- [Fiber](https://github.com/gofiber/fiber) - Framework web inspirado no Express.js e desenvolvido sobre o Fasthttp.
- [GORM](https://gorm.io/) - ORM completo, flexível e amplamente testado para Go.

### C & C++
- [Conan](https://conan.io/) - Gerenciador de pacotes C e C++ descentralizado, multi-plataforma e moderno.
- [CMake](https://cmake.org/) - O gerador de sistemas de compilação padrão na indústria moderna de software em C++.
- [fmt](https://github.com/fmtlib/fmt) - Biblioteca aberta de formatação de texto rápida e segura (adotada no padrão C++20).

---

## 🤝 Como Contribuir

Contribuições são super bem-vindas! Este projeto vive da curadoria colaborativa da comunidade técnica.

1. Faça um Fork do projeto.
2. Crie uma branch para sua adição: `git checkout -b feature/minha-sugestao`.
3. Adicione o recurso no arquivo correspondente respeitando o formato:
   ```markdown
   - [Nome da Ferramenta](https://link-oficial.com) - Descrição clara e concisa em português.
   ```
4. Verifique se o link está acessível e ativo.
5. Abra um Pull Request detalhando o motivo da inclusão.

Consulte o [CONTRIBUTING.md](CONTRIBUTING.md) para obter mais detalhes sobre as diretrizes de submissão.

---

## 📋 Planejamento Interno

Para conferir o planejamento estratégico de evolução do projeto, critérios de curadoria e métricas de crescimento, consulte o documento interno em [docs/PLANNING.md](docs/PLANNING.md).

---

## 📄 Licença

Distribuído sob a licença **MIT**. Veja [LICENSE](LICENSE) para mais informações.

<div align="center">
Feito com dedicação pela comunidade de desenvolvedores. Deixe uma ⭐ se este repositório te ajudou!
</div>
