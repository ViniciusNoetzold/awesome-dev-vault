# 🧭 Planejamento Estratégico & Roadmap do Projeto
> **Documento Interno de Gestão do Repositório**  
> *Este documento detalha as metas, fases de execução, critérios de curadoria e plano de crescimento para o repositório `awesome-dev-vault`.*

---

## 🎯 1. Visão Geral & Objetivos

O **Awesome Dev Vault** foi concebido para ser uma referência indispensável para desenvolvedores, designers e especialistas em segurança, reunindo o "estado da arte" em ferramentas e recursos com curadoria refinada.

### Metas Chave
1. **Curadoria de Alto Nível**: Cada ferramenta listada deve resolver um problema real com excelência comprovada.
2. **Zero Links Quebrados**: Automatizar a validação de URLs via GitHub Actions.
3. **Engajamento Comunitário**: Atrair contribuidores open-source com templates simples e feedback ágil em Pull Requests.
4. **Alcançar 1.000+ estrelas**: Posicionar o repositório nos trending topics do GitHub em tópicos de desenvolvimento e segurança.

---

## 🗺️ 2. Fases de Execução (Roadmap)

```mermaid
graph LR
    A[Fase 1: Fundação] --> B[Fase 2: Comunidade & CI]
    B --> C[Fase 3: Portal Web Interativo]
    C --> D[Fase 4: Expansão & Newsletter]
```

### 📍 Fase 1: Fundação & Curadoria Base (Concluída)
- [x] Criação do repositório no GitHub (`ViniciusNoetzold/awesome-dev-vault`).
- [x] Estruturação das 5 macro-categorias no `README.md`:
  - 🛡️ Segurança & AppSec
  - 🎨 Web Design & UI/UX
  - 🛠️ Desenvolvimento & Ferramentas Dev
  - 🧠 Skills, Carreira & AI Agents
  - 💻 Linguagens & Ecossistemas
- [x] Redação do guia de contribuição (`CONTRIBUTING.md`) e licença MIT (`LICENSE`).
- [x] Criação deste documento mestre de planejamento (`docs/PLANNING.md`).

### 📍 Fase 2: Automação, Governança & CI/CD (Próximos Passos)
- [ ] Implementar GitHub Action para rodar **Lychee / markdown-link-check** semanalmente.
- [ ] Criar templates de Issues (`.github/ISSUE_TEMPLATE/`):
  - `add-resource.yml` (formulário para sugerir novas ferramentas).
  - `report-broken-link.yml` (para avisar sobre links fora do ar).
- [ ] Configurar GitHub Action de boas-vindas automáticas para novos contribuidores.
- [ ] Adicionar badges dinâmicos de contagem de itens curados.

### 📍 Fase 3: Portal Web Interativo (awesome-dev-vault.vercel.app)
- [ ] Transformar o conteúdo do Markdown em um banco de dados leve (JSON/YAML).
- [ ] Desenvolver um site estático moderno com **Astro** ou **Next.js + Tailwind + shadcn/ui**.
- [ ] Funcionalidades do Portal:
  - Busca instantânea com atalho `/` (fuzzy search).
  - Filtros por tags (`Open Source`, `Gratuito`, `CLI`, `Web`, `Docker`).
  - Botão de "Copiar Link" ou "Instalar via Terminal" para ferramentas CLI.

### 📍 Fase 4: Expansão, Newsletter & Parcerias
- [ ] Lançamento de uma mini-newsletter mensal: *"O que há de novo no Dev Vault"*.
- [ ] Abertura para patrocínios de ferramentas dev via **GitHub Sponsors**.
- [ ] Submissão do repositório à lista oficial [sindresorhus/awesome](https://github.com/sindresorhus/awesome).

---

## 💎 3. Critérios de Curadoria (Quality Gate)

Para manter a integridade e relevância da lista, qualquer ferramenta submetida deve atender aos seguintes requisitos:

1. **Reputação & Manutenção Ativa**:
   - Projetos no GitHub devem ter commits recentes nos últimos 6 a 12 meses.
   - Repositórios arquivados ou abandonados devem ser removidos na auditoria trimestral.
2. **Utilidade Prática Imediata**:
   - A ferramenta deve resolver um gargalo real de desenvolvimento, segurança ou design.
3. **Padrão de Descrição**:
   - Descrições concisas (1 a 2 linhas), em português claro e objetivo, destacando o diferencial da ferramenta.
4. **Sem Spam / Auto-promoção Desordenada**:
   - Projetos próprios são permitidos via PR, desde que tenham documentação clara e tragam valor genuíno.

---

## 📢 4. Estratégia de Lançamento & Divulgação

| Canal | Ação Planejada | Público-Alvo |
| :--- | :--- | :--- |
| **Reddit** (`r/webdev`, `r/programming`, `r/brdev`) | Post compartilhando o repositório como recurso gratuito para a comunidade | Desenvolvedores globais e comunidade brasileira |
| **TabNews** | Artigo detalhando as melhores ferramentas de segurança e produtividade curadas na lista | Desenvolvedores e estudantes de tecnologia |
| **Twitter / X & LinkedIn** | Threads destacando ferramentas pouco conhecidas que estão no repositório | Tech leads, seniores e designers |
| **Hacker News (Show HN)** | Submissão do repositório com título focado na curadoria limpa e sem ruído | Engenheiros e entusiastas open-source |

---

## 🔄 5. Checklist de Manutenção Trimestral
- [ ] Rodar auditoria completa de links inativos.
- [ ] Atualizar versões de ferramentas destacadas (ex: migrações de frameworks).
- [ ] Revisar e mesclar PRs pendentes da comunidade.
- [ ] Avaliar inclusão de novas tendências emergentes (novas ferramentas de IA, novos runtimes, etc.).
