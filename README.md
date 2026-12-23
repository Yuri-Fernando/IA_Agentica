# 🤖 Claude Skills · Ecossistema Jarvis, Hermes e Claw — hub de skills, agentes e MCP servers para IA agentiva

### Claude Code · Codex · OpenCode · MCP · n8n · Git submodules · AIOX · Graphify · Obsidian · IA local

![tipo](https://img.shields.io/badge/tipo-hub%20de%20P%26D-2a78d6) ![subm%C3%B3dulos](https://img.shields.io/badge/subm%C3%B3dulos-46%20entradas-2a78d6) ![licen%C3%A7a](https://img.shields.io/badge/licen%C3%A7a-composite-4a5563)

## Status

🔵 **Pesquisa / P&D — Ecossistema ativo e em evolução contínua**

Hub de submódulos Git: os componentes de terceiros são integrados e estudados aqui; o estado de cada frente está em [Estado Atual](#-estado-atual) e a lista de submódulos em [Submódulos](#-submódulos).

---

### Infraestrutura modular e em evolução contínua para desenvolvimento com IA agentiva

---

## Descrição / Contexto

Infraestrutura modular e em evolução contínua para desenvolvimento com IA agentiva.

O **Claude Skills — Ecossistema Jarvis** é uma infraestrutura experimental para desenvolvimento assistido por IA, reunindo **skills, agentes, MCP servers, memória, contexto, ferramentas, workflows e automação** em uma arquitetura modular baseada em Git e submódulos.

Atualmente, o ecossistema integra **45 repositórios**, organizados como componentes reutilizáveis para desenvolvimento com IA agentiva. Esse número não representa um estado final: novos frameworks, ferramentas, agentes, runtimes, MCP servers e capacidades são continuamente estudados, avaliados e incorporados conforme novas necessidades e experimentos surgem.

O princípio central do projeto é construir uma **infraestrutura própria e independente de fornecedor**, capaz de integrar diferentes agentes e runtimes — incluindo **Claude, Codex, OpenCode, OpenClaw, Hermes e agentes próprios** — sem depender rigidamente de uma única empresa, modelo ou plataforma.

---

## 🎯 Objetivo

A proposta do ecossistema é construir uma camada própria e reutilizável para **Agentic AI**, capaz de organizar:

```mermaid
flowchart TB
    subgraph R1[" "]
        direction LR
        a["Agent"] --> o["Orchestration"] --> s["Skills / Tools"] --> m["Memory / Context"]
    end
    subgraph R2[" "]
        direction LR
        mcp["MCP / APIs"] --> ex["Execution"] --> ob["Observability / Knowledge"]
    end
    R1 --> R2
    style R1 fill:none,stroke:none
    style R2 fill:none,stroke:none
```

A infraestrutura já reúne **skills, agentes, MCP servers, memória persistente, Graphify, ferramentas de planejamento, engenharia de software, automação, marketing, design e pesquisa**.

---

## 🔬 Linha de Pesquisa — Pesquisa e Desenvolvimento Contínuos

Este projeto é tratado como um **laboratório vivo de Agentic AI**.

A arquitetura está permanentemente em estudo, sendo modificada e ampliada para testar diferentes maneiras de:

- Orquestrar agentes;
- Integrar runtimes;
- Executar IA local;
- Conectar ferramentas;
- Automatizar projetos;
- Compartilhar contexto;
- Integrar memória;
- Distribuir tarefas;
- Coordenar ambientes heterogêneos;
- Construir infraestrutura independente de fornecedor.

O objetivo não é simplesmente reunir ferramentas, mas estudar como essas ferramentas podem **trabalhar juntas em um sistema maior e coordenado**.

---

## Runtimes e Agentes em Estudo

A infraestrutura é projetada para experimentar diferentes ambientes de IA:

```mermaid
flowchart LR
    subgraph rt["Runtimes e agentes"]
        r1["Claude"]
        r2["Codex"]
        r3["OpenCode"]
        r4["OpenClaw"]
        r5["Hermes"]
        r6["Agentes Próprios"]
        r7["Jarvis / Arquiteturas Proprietárias"]
    end
    rt --> inf["Agentic AI Infrastructure"]
```

A proposta é permitir que cada runtime possa contribuir com suas próprias capacidades, mantendo uma camada comum de:

- Skills;
- Agents;
- Memory;
- Context;
- Tools;
- MCP;
- Orchestration;
- Execution.

Essa abordagem já faz parte da arquitetura atual do ecossistema.

---

## Infraestrutura Local, VPS e Edge AI

Uma das linhas atuais de P&D é estudar diferentes formas de execução da infraestrutura agentiva.

#### Ambientes pesquisados

- **Windows local**;
- **VPS / servidores remotos**;
- **Mac Mini**;
- Ambientes on-premise;
- Execução híbrida;
- IA local;
- Modelos nativos;
- Serviços cloud.

A ideia é descobrir a melhor distribuição entre:

```text
Local
   +
VPS
   +
Mac Mini
   +
Cloud
   +
IA Local
   +
IA Cloud
```

dependendo do tipo de tarefa, custo, privacidade, latência e capacidade computacional necessária.

---

## OpenClaw e Hermes

O ecossistema está estudando especialmente a integração de runtimes como **OpenClaw e Hermes**, inclusive em diferentes ambientes de execução.

Essa pesquisa inclui:

- Execução local;
- Execução em Windows;
- Execução em servidores;
- Integração com automações;
- Coordenação entre agentes;
- Uso combinado com outras ferramentas;
- Experimentação de runtimes independentes.

O objetivo é avaliar como diferentes runtimes podem atuar dentro de uma arquitetura maior, em vez de ficarem isolados.

---

## Mac Mini como Nó de Automação

Outra linha de pesquisa é a utilização de um **Mac Mini como nó dedicado de automação e execução de IA**.

A ideia é explorar uma arquitetura na qual o Mac Mini possa atuar como um componente especializado para:

```mermaid
flowchart LR
    j["JARVIS / Orchestrator"] --> mm["Mac Mini"] --> la["IA Local / Native Apps"] --> au["Automations"] --> es["External Systems"]
```

Essa abordagem pode permitir executar aplicações e capacidades específicas de forma local, mantendo o restante da infraestrutura distribuído.

O estudo considera o Mac Mini como uma possível **camada de execução dedicada** dentro do ecossistema.

---

## IA Local e Modelos Nativos

Uma das linhas centrais da P&D é reduzir a dependência de serviços externos sempre que fizer sentido.

A infraestrutura está sendo construída para permitir a experimentação com:

- LLMs locais;
- Modelos on-premise;
- Modelos nativos;
- Runtimes locais;
- Inferência local;
- Gateways multi-provider;
- Roteamento entre modelos.

Objetivos:

- Privacidade;
- Controle;
- Menor dependência de fornecedores;
- Redução de latência em determinados cenários;
- Experimentação com arquiteturas locais;
- Maior autonomia da infraestrutura.

---

## 🏗️ Arquitetura Híbrida

A visão de execução é híbrida:

```mermaid
flowchart LR
    core["JARVIS / Core"]
    core --> win["Windows"] --> lai["Local AI"]
    core --> vps["VPS"] --> svc["Services"]
    core --> mac["Mac Mini"] --> nai["Native AI"]
    lai --> orq["Orchestration"]
    svc --> orq
    nai --> orq
    orq --> ext["External Systems"]
```

Cada ambiente pode assumir responsabilidades diferentes, enquanto o núcleo mantém a coordenação.

---

## Automação de Sistemas

Uma das metas da pesquisa é transformar a infraestrutura em uma **camada central de automação**, capaz de coordenar:

- Projetos;
- Código;
- Documentos;
- Sistemas;
- APIs;
- Workflows;
- Agentes;
- Ferramentas;
- Processos empresariais.

O sistema busca evoluir de:

```mermaid
flowchart LR
    a1["Automation"] --> a2["Workflow"] --> a3["Agent"] --> a4["Orchestrated Agent"] --> a5["Autonomous System"]
```

---

## Integração com n8n

O **n8n** faz parte da camada de automação do ecossistema e é utilizado para conectar agentes e workflows a diferentes serviços.

A arquitetura permite:

```mermaid
flowchart LR
    ag["Agent"] --> n8["n8n"] --> wf["Workflow"] --> api["API / CRM / Database / Service"] --> ex["Execution"]
```

O n8n atua como camada visual de execução e integração, enquanto a camada agentiva pode decidir o que deve ser executado.

O ecossistema já possui inclusive integração experimental relacionada a `n8n-mcp` para conexão entre agentes e workflows.

---

## Integração de Projetos

Uma das principais metas é utilizar esta infraestrutura como uma camada de conexão entre os diferentes projetos desenvolvidos no ecossistema.

A visão é:

```mermaid
flowchart TB
    subgraph proj["Projetos"]
        direction LR
        pa["Projeto A"]
        pb["Projeto B"]
        pc["Projeto C"]
        pd["Projeto D"]
        ps["Projeto SaaS"]
        pr["Projeto de Pesquisa"]
    end
    proj --> cl["Context Layer"] --> al["Agent Layer"] --> orq["Orchestration"] --> jv["JARVIS"]
```

Assim, os projetos deixam de ser apenas repositórios independentes e passam a funcionar como **componentes de um ecossistema maior de IA e automação**.

---

## Memória Persistente

O sistema possui uma camada de memória persistente para manter:

- Perfil;
- Contexto;
- Decisões técnicas;
- Preferências;
- Regras;
- Feedback;
- Conhecimento de projeto.

A arquitetura atual utiliza diferentes camadas de persistência:

```mermaid
flowchart LR
    F["File Layer"] --> V["Vault Layer"] --> C["Cloud Layer"]
```

com componentes como:

```text
MongoDB
Supabase
Obsidian
```

Essa camada permite transportar contexto entre sessões e projetos.

---

## Graphify e Context Engineering

O **Graphify** adiciona uma camada de conhecimento estrutural baseada em:

- AST;
- Relações entre arquivos;
- Relações semânticas;
- Contexto arquitetural.

Fluxo:

```mermaid
flowchart LR
    cb["Codebase"] --> ast["AST + Semantic Analysis"] --> kg["Knowledge Graph"] --> rc["Relevant Context"] --> ag["Agent"]
```

O ecossistema registra uma redução de **71,5× no volume de tokens consultados por sessão** no cenário descrito pela implementação.

---

## Orquestração de Agentes

O ambiente atual possui **10 agentes AIOX especializados**:

```text
@dev
@qa
@architect
@pm
@po
@sm
@analyst
@data-engineer
@ux-design
@devops
```

Esses agentes participam de etapas como:

- Planejamento;
- Implementação;
- Testes;
- Arquitetura;
- Documentação;
- Deploy;
- Manutenção.

---

## MCP e Tooling

A camada de MCP é utilizada para conectar agentes a ferramentas externas.

Atualmente, o ecossistema possui **3 MCP servers principais**, incluindo:

- GitNexus;
- OmniRoute;
- Obsidian Master Kit.

A ideia é ampliar progressivamente essa camada para permitir que agentes possam descobrir e utilizar diferentes ferramentas de maneira coordenada.

---

## Skills Discovery

Uma das características do ecossistema é tratar descoberta de capacidades como parte do próprio processo de desenvolvimento.

```mermaid
flowchart LR
    fs["/find-skills tarefa"] --> d["Discovery"] --> s["Seleção de skill"] --> e["Execução"]
```

Caso uma capacidade não exista:

```text
/skill-forge "nova capacidade"
```

A abordagem permite construir e ampliar continuamente o conjunto de competências disponíveis para os agentes.

---

## 🧩 Submódulos

O hub agrega os componentes abaixo como **submódulos Git** (lista gerada a partir de [`.gitmodules`](.gitmodules); descrições e uso de cada um estão em [`MASTER-INDEX.md`](MASTER-INDEX.md)). Algumas entradas apontam para o mesmo upstream em caminhos diferentes.

| Caminho | Upstream | Estado |
|---|---|---|
| `n8n-mcp/` | [czlonkowski/n8n-mcp](https://github.com/czlonkowski/n8n-mcp) | submódulo de terceiro, fixado por commit |
| `aiox-core/` | [SynkraAI/aiox-core](https://github.com/SynkraAI/aiox-core) | submódulo de terceiro, fixado por commit |
| `agent-skills-context-eng/` | [muratcankoylan/agent-skills-for-context-engineering](https://github.com/muratcankoylan/agent-skills-for-context-engineering) | submódulo de terceiro, fixado por commit |
| `agent-skills-context-engineering/` | [muratcankoylan/agent-skills-for-context-engineering](https://github.com/muratcankoylan/agent-skills-for-context-engineering) | submódulo de terceiro, fixado por commit |
| `agent-skills-for-context-engineering/` | [muratcankoylan/agent-skills-for-context-engineering](https://github.com/muratcankoylan/agent-skills-for-context-engineering) | submódulo de terceiro, fixado por commit |
| `ai-marketing-claude/` | [zubair-trabzada/ai-marketing-claude](https://github.com/zubair-trabzada/ai-marketing-claude) | submódulo de terceiro, fixado por commit |
| `aios-core/` | [SynkraAI/aios-core](https://github.com/SynkraAI/aios-core) | submódulo de terceiro, fixado por commit |
| `ai-sales-team-claude/` | [zubair-trabzada/ai-sales-team-claude](https://github.com/zubair-trabzada/ai-sales-team-claude) | submódulo de terceiro, fixado por commit |
| `anthropics-skills/` | [anthropics/skills](https://github.com/anthropics/skills) | submódulo de terceiro, fixado por commit |
| `antigravity-awesome-skills/` | [sickn33/antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills) | submódulo de terceiro, fixado por commit |
| `antigravity-kit/` | [vudovn/antigravity-kit](https://github.com/vudovn/antigravity-kit) | submódulo de terceiro, fixado por commit |
| `awesome-agent-skills/` | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | submódulo de terceiro, fixado por commit |
| `awesome-claude-code/` | [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | submódulo de terceiro, fixado por commit |
| `awesome-claude-skills/` | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | submódulo de terceiro, fixado por commit |
| `claude-code-templates/` | [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) | submódulo de terceiro, fixado por commit |
| `claude-mem/` | [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | submódulo de terceiro, fixado por commit |
| `claude-skills/` | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | submódulo de terceiro, fixado por commit |
| `context7/` | [upstash/context7](https://github.com/upstash/context7) | submódulo de terceiro, fixado por commit |
| `context-mode/` | [mksglu/context-mode](https://github.com/mksglu/context-mode) | submódulo de terceiro, fixado por commit |
| `everything-claude-code/` | [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) | submódulo de terceiro, fixado por commit |
| `firecrawl-claude-plugin/` | [firecrawl/firecrawl-claude-plugin](https://github.com/firecrawl/firecrawl-claude-plugin) | submódulo de terceiro, fixado por commit |
| `get-shit-done/` | [gsd-build/get-shit-done](https://github.com/gsd-build/get-shit-done) | submódulo de terceiro, fixado por commit |
| `GitNexus/` | [abhigyanpatwari/GitNexus](https://github.com/abhigyanpatwari/GitNexus) | submódulo de terceiro, fixado por commit |
| `goviralbro/` | [charlesdove977/goviralbro](https://github.com/charlesdove977/goviralbro) | submódulo de terceiro, fixado por commit |
| `graphify/` | [safishamsi/graphify](https://github.com/safishamsi/graphify) | submódulo de terceiro, fixado por commit |
| `higgsfield-seedance2-jineng/` | [beshuaxian/higgsfield-seedance2-jineng](https://github.com/beshuaxian/higgsfield-seedance2-jineng) | submódulo de terceiro, fixado por commit |
| `marketingskills/` | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | submódulo de terceiro, fixado por commit |
| `massgen/` | [massgen/massgen](https://github.com/massgen/massgen) | submódulo de terceiro, fixado por commit |
| `MiroFish/` | [666ghj/MiroFish](https://github.com/666ghj/MiroFish) | submódulo de terceiro, fixado por commit |
| `notebooklm-skill/` | [PleasePrompto/notebooklm-skill](https://github.com/PleasePrompto/notebooklm-skill) | submódulo de terceiro, fixado por commit |
| `obsidian-master-kit/` | [melgarafael/obsidian-master-kit](https://github.com/melgarafael/obsidian-master-kit) | submódulo de terceiro, fixado por commit |
| `obsidian-skills/` | [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) | submódulo de terceiro, fixado por commit |
| `OmniRoute/` | [diegosouzapw/OmniRoute](https://github.com/diegosouzapw/OmniRoute) | submódulo de terceiro, fixado por commit |
| `OpenSpec/` | [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | submódulo de terceiro, fixado por commit |
| `pixel-agents/` | [pablodelucca/pixel-agents](https://github.com/pablodelucca/pixel-agents) | submódulo de terceiro, fixado por commit |
| `planning-with-files/` | [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | submódulo de terceiro, fixado por commit |
| `ralph-claude-code/` | [frankbria/ralph-claude-code](https://github.com/frankbria/ralph-claude-code) | submódulo de terceiro, fixado por commit |
| `remotion/` | [remotion-dev/remotion](https://github.com/remotion-dev/remotion) | submódulo de terceiro, fixado por commit |
| `rtk/` | [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | submódulo de terceiro, fixado por commit |
| `skills/` | [trailofbits/skills](https://github.com/trailofbits/skills) | submódulo de terceiro, fixado por commit |
| `skyreels-v2/` | [SkyworkAI/SkyReels-V2](https://github.com/SkyworkAI/SkyReels-V2) | submódulo de terceiro, fixado por commit |
| `superpowers/` | [obra/superpowers](https://github.com/obra/superpowers) | submódulo de terceiro, fixado por commit |
| `superpowers-marketplace/` | [obra/superpowers-marketplace](https://github.com/obra/superpowers-marketplace) | submódulo de terceiro, fixado por commit |
| `trailofbits-skills/` | [trailofbits/skills](https://github.com/trailofbits/skills) | submódulo de terceiro, fixado por commit |
| `ui-ux-pro-max-skill/` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | submódulo de terceiro, fixado por commit |
| `xquads-squads/` | [ohmyjahh/xquads-squads](https://github.com/ohmyjahh/xquads-squads) | submódulo de terceiro, fixado por commit |

---

## 🛠️ Tecnologias

**Agentes e runtimes:** Claude Code · Codex · OpenCode · OpenClaw e Hermes (em estudo) · agentes AIOX.

**Ferramentas e protocolos:** MCP (GitNexus, OmniRoute, Obsidian Master Kit) · n8n (via `n8n-mcp`) · Graphify · claude-mem · context-mode · rtk.

**Organização:** Git e submódulos · skills em Markdown (`SKILL.md`) · Obsidian.

**Infraestrutura em estudo:** Windows, VPS, Mac Mini como nó de automação, IA local e modelos nativos.

---

## 📊 Estado Atual

| Componente | Estado |
|---|---|
| **45 Repositórios** | ✅ Integrados |
| **1553 Skills** | ✅ Disponíveis |
| **10 Agentes AIOX** | ✅ Integrados |
| **3 MCP Servers** | ✅ Integrados |
| **Memory Persistente** | ✅ Ativa |
| **Graphify** | ✅ Integrado |
| **OpenClaw** | 🔬 Em estudo |
| **Hermes** | 🔬 Em estudo |
| **Windows Agent Runtime** | 🔬 Em estudo |
| **VPS Infrastructure** | 🔬 Em estudo |
| **Mac Mini Automation Node** | 🔬 Em estudo |
| **IA Local / Native AI** | 🔬 Em estudo |
| **Integração entre runtimes** | 🔄 Contínua |
| **Expansão do ecossistema** | 🔄 Contínua |

---

## 🚀 O que este projeto demonstra

- Engenharia de infraestrutura para IA agentiva;
- Orquestração de múltiplos agentes;
- Provider-agnostic architecture;
- Context Engineering;
- Memory Systems;
- Knowledge Graphs;
- MCP;
- Tool Integration;
- Workflow Orchestration;
- Automação;
- IA local;
- Infraestrutura VPS;
- Edge / Local AI;
- Integração de runtimes;
- Desenvolvimento assistido por IA;
- Organização de ecossistemas Git;
- Pesquisa aplicada em Agentic AI.

---

## 🔭 Visão de Longo Prazo — Fluxo de Evolução

```mermaid
flowchart TB
    subgraph R1[" "]
        direction LR
        e1["45 repos atuais"] --> e2["Avaliação de novas ferramentas"] --> e3["Teste de novos runtimes"] --> e4["OpenClaw / Hermes / Outros"]
    end
    subgraph R2[" "]
        direction LR
        e5["IA Local / Native AI"] --> e6["Windows / VPS / Mac Mini"] --> e7["Novas integrações"] --> e8["Orquestração"]
    end
    subgraph R3[" "]
        direction LR
        e9["Automação"] --> e10["Novo estado do ecossistema"] --> e11["Repetição contínua"]
    end
    R1 --> R2
    R2 --> R3
    style R1 fill:none,stroke:none
    style R2 fill:none,stroke:none
    style R3 fill:none,stroke:none
```

> **O ecossistema não possui um estado final fixo. Cada novo runtime, ferramenta, agente ou ambiente pode se tornar um novo componente da infraestrutura.**

---

## 🗺️ Roadmap de P&D

A pesquisa atual está concentrada em:

- Maior abstração entre agentes e providers;
- Integração de múltiplos runtimes;
- OpenClaw no Windows;
- Hermes;
- Execução em VPS;
- Mac Mini como nó de automação;
- IA local;
- Modelos nativos;
- Infraestrutura híbrida;
- Agent-to-Agent communication;
- Tool orchestration;
- Memory persistente;
- Knowledge Graphs;
- Avaliação automática de agentes;
- Observabilidade;
- Execução local-first;
- Agentes próprios;
- Automação entre projetos.

A direção é evoluir de um conjunto de ferramentas integradas para uma **infraestrutura própria, distribuída, modular e continuamente adaptável para Agentic AI**.

---

## 📚 Documentação

| Documento | Conteúdo |
|---|---|
| [`MASTER-INDEX.md`](MASTER-INDEX.md) | Lista dos repositórios com descrições, URLs e uso de cada submódulo |
| [`SKILLS-REFERENCE.md`](SKILLS-REFERENCE.md) | Índice das skills disponíveis |
| [`MCP-SERVERS.md`](MCP-SERVERS.md) | Guia dos MCP servers integrados |
| [`INSTALLATION.md`](INSTALLATION.md) | Passo a passo para clonar, instalar e usar o ecossistema |

---

## ⚠️ Limitações

- Os componentes em `🔬 Em estudo` (OpenClaw, Hermes, VPS, Mac Mini, IA local) ainda não estão integrados.
- Os submódulos são projetos de terceiros, fixados por commit; este repositório não os atualiza automaticamente.
- As contagens (repositórios, skills, agentes, MCP servers) refletem o estado documentado em `MASTER-INDEX.md` e `SKILLS-REFERENCE.md`, não uma medição contínua.

---

## Status

🔵 **Pesquisa / P&D — Ecossistema ativo e em evolução contínua**

O **Claude Skills — Ecossistema Jarvis** permanece em estudo e desenvolvimento constante.

A infraestrutura atual é apenas o estado presente de uma arquitetura que continua sendo ampliada para conectar:

```mermaid
flowchart TB
    subgraph comp["Componentes"]
        direction LR
        c1["Agents · Skills · MCP"]
        c2["Memory · Context · Graph"]
        c3["n8n · OpenClaw · Hermes"]
        c4["VPS · Windows · Mac Mini"]
        c5["Local AI · Native AI · Projects"]
    end
    comp --> eco["JARVIS ECOSYSTEM"]
```

O objetivo é construir uma infraestrutura em que **novos agentes, novos runtimes, novos dispositivos e novas ferramentas possam ser incorporados continuamente**, permitindo que a capacidade total do ecossistema cresça sem ficar presa a uma única plataforma.

Este projeto é tratado como um **laboratório vivo de Pesquisa e Desenvolvimento**, no qual a arquitetura é constantemente testada, melhorada, conectada e reorganizada conforme novas tecnologias e necessidades aparecem.

---

## 🤖 Autor

**Yuri Fernando Dubbern**

Engenharia Elétrica · Ciência da Computação · Inteligência Artificial ·
Sistemas Embarcados · Projeto de Hardware · Pesquisa e Desenvolvimento

[LinkedIn](https://www.linkedin.com/in/yuridubbern) · [GitHub](https://github.com/Yuri-Fernando) · [Lattes](http://lattes.cnpq.br/7151392692642166) · [Linktree](https://linktr.ee/yuri.f.dubbern)

---

## Licença

MIT — ver [LICENSE](LICENSE). Vale para o conteúdo próprio; cada submódulo mantém a licença do repositório de origem.
