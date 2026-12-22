
<!-- ====================================================== -->
<!--           LETÍCIA REGES | SYSTEM VERSION 5.0           -->
<!-- ====================================================== -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=240&color=0:0D0D0D,50:7F1D1D,100:DC2626&text=LETÍCIA%20REGES&fontSize=50&fontColor=F5F5F7&fontAlignY=36&desc=IT%20OPERATIONS%20%7C%20DATA%20%7C%20SYSTEMS&descAlignY=57&descSize=17&animation=fadeIn" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=19&duration=3000&pause=1000&color=EF4444&center=true&vCenter=true&width=850&lines=Inicializando+sistema+5.0...;An%C3%A1lise+de+Dados+%7C+Business+Intelligence;Desenvolvimento+de+Sistemas+%7C+APIs+REST;Linux+%7C+Docker+%7C+Prometheus+%7C+Grafana;Transformando+dados+em+decis%C3%B5es;Transformando+problemas+em+solu%C3%A7%C3%B5es;System+online.+Welcome+to+my+GitHub." alt="Typing SVG"/>

<br>

![Status](https://img.shields.io/badge/SYSTEM-ONLINE-DC2626?style=for-the-badge)
![Version](https://img.shields.io/badge/VERSION-5.0-DC2626?style=for-the-badge)
![Focus](https://img.shields.io/badge/FOCUS-IT_OPERATIONS_%26_SYSTEMS-DC2626?style=for-the-badge)

<a href="https://www.linkedin.com/in/let%C3%ADcia-valentim-reges/">
<img src="https://img.shields.io/badge/LinkedIn-0D0D0D?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>
<a href="mailto:leticiaregesvalentim@gmail.com">
<img src="https://img.shields.io/badge/Email-0D0D0D?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>

</div>

---

## `01 > SYSTEM.IDENTITY`

```yaml
user: Letícia Valentim Reges
location: São Paulo, Brasil
education: Análise e Desenvolvimento de Sistemas
university: UNICID

professional_focus:
  - IT Operations & Infrastructure Monitoring
  - Data Analytics & Business Intelligence
  - Systems Analysis & Development
  - IT Support & Service Management
  - Database & API Integration

interests:
  - Artificial Intelligence
  - Cybersecurity
  - Automation
  - Data Engineering

status: Available for opportunities
system_version: 5.0
```

---

## `02 > ABOUT.ME`

Muito prazer! Sou Letícia Reges, estudante de **Análise e Desenvolvimento de Sistemas** e profissional em formação na área de Tecnologia da Informação.

Minha trajetória conecta experiência profissional, análise de dados, desenvolvimento de sistemas e resolução de problemas.

Mais do que aprender linguagens de programação, busco compreender como a tecnologia pode melhorar processos, solucionar problemas operacionais e apoiar decisões de negócio.

Atualmente, desenvolvo soluções que conectam monitoramento de infraestrutura, gestão de incidentes, APIs REST, bancos de dados e análise de indicadores. No OpsGuard, simulei falhas, investiguei limites de requisições de APIs e validei a recuperação de serviços em um ambiente Linux/WSL2.

Minha experiência profissional no CREA-SP e na Icomon Tecnologia também contribuiu para desenvolver uma visão analítica, organização, comunicação com usuários e atenção à qualidade das informações.

**Meu objetivo é construir soluções que façam sentido tanto para a tecnologia quanto para o negócio.**

---

## `03 > FEATURED.PROJECTS`

### OpsGuard | IT Operations & Monitoring

![Python](https://img.shields.io/badge/Python-7F1D1D?style=flat-square&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-7F1D1D?style=flat-square&logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-7F1D1D?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-7F1D1D?style=flat-square&logo=grafana&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-7F1D1D?style=flat-square&logo=postgresql&logoColor=white)
![CI](https://github.com/regezxs/ops-guard-it-monitoring/actions/workflows/ci.yml/badge.svg)

Plataforma local de observabilidade e operações de TI que integra coleta de métricas, monitoramento de serviços HTTP, alertas, persistência de dados e gerenciamento de incidentes.

| Entrega | Resultado |
| :--- | ---: |
| Painéis Grafana | 13 |
| Regras de alerta | 10 |
| Endpoints REST | 12 |
| Tabelas PostgreSQL | 5 |
| Canais Discord | 4 |
| Testes unitários aprovados | 17/17 |

- Monitoramento de CPU, memória e disco em Linux/WSL2.
- Alertas por severidade via Alertmanager e Discord.
- Registro automático de incidentes por webhook, reconhecimento e histórico de recuperação.
- Tratamento de rate limits, cache, backoff e falhas de persistência.
- Dashboard próprio integrado ao FastAPI e validação contínua com GitHub Actions.

```mermaid
flowchart LR
    A[Python Collector] --> B[Prometheus]
    A --> C[(PostgreSQL)]
    B --> D[Grafana]
    B --> E[Alertmanager]
    E --> F[Discord]
    E --> G[FastAPI]
    G <--> C
    G --> H[Operations Center]
    classDef red fill:#7F1D1D,stroke:#EF4444,color:#fff;
    class A,B,C,D,E,F,G,H red;
```

**Diferencial:** investigação de falhas reais de rate limit e simulações controladas de indisponibilidade do exporter e do PostgreSQL, com validação da recuperação. Projeto de laboratório, sem implantação em produção.

<div align="center">
<img src="https://raw.githubusercontent.com/regezxs/ops-guard-it-monitoring/main/images/frontend/dashboard-overview.png" width="95%" alt="OpsGuard Operations Center"/>
</div>

[![Repository](https://img.shields.io/badge/Explorar_projeto-DC2626?style=for-the-badge&logo=github&logoColor=white)](https://github.com/regezxs/ops-guard-it-monitoring)

---

### SmartDesk | IT Service Management

![Python](https://img.shields.io/badge/Python-0D0D0D?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0D0D0D?style=flat-square&logo=fastapi&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-0D0D0D?style=flat-square&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-0D0D0D?style=flat-square&logo=javascript&logoColor=white)

Sistema de gerenciamento de chamados de TI desenvolvido para simular a operação de uma central de suporte técnico e gestão de serviços.

O projeto conecta banco de dados relacional, API REST e interface web, aplicando conceitos de suporte N1, N2 e N3.

**Principais funcionalidades:**

- Gerenciamento e consulta de chamados.
- Classificação por categoria, prioridade e status.
- Controle de níveis de suporte.
- Histórico de alterações e rastreabilidade.
- Integração entre front-end, API e banco de dados.
- Documentação e testes de endpoints com Swagger.
- Controle de usuários e acesso à interface.
- Registro de datas de atendimento e resolução.

**Competências aplicadas:** desenvolvimento back-end, APIs REST, SQL, modelagem relacional, integração de sistemas, troubleshooting e ITSM.

[![Repository](https://img.shields.io/badge/Explorar_projeto-DC2626?style=for-the-badge&logo=github&logoColor=white)](https://github.com/regezxs/smartdesk-it-service-management)

---

### Business Intelligence | Sales Analysis

![Power BI](https://img.shields.io/badge/Power_BI-0D0D0D?style=flat-square&logo=powerbi&logoColor=white)
![Python](https://img.shields.io/badge/Python-0D0D0D?style=flat-square&logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-0D0D0D?style=flat-square&logo=mysql&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-0D0D0D?style=flat-square&logo=pandas&logoColor=white)

Projeto de Business Intelligence desenvolvido de ponta a ponta utilizando dados reais do e-commerce brasileiro disponibilizados pela Olist.

O projeto contempla ingestão, tratamento, validação, exploração, modelagem e visualização de dados.

#### Indicadores analisados

| Indicador | Resultado |
| :--- | ---: |
| Faturamento bruto de pedidos entregues | R$ 13.221.498,11 |
| Pedidos entregues | 96.478 |
| Ticket médio | R$ 137,04 |
| Itens vendidos | 110.197 |
| Taxa de cancelamento | 0,63% |
| Avaliação média | 4,09/5 |

#### Pipeline de dados

```mermaid
flowchart LR
    A[Dataset Olist] --> B[Python]
    B --> C[(MySQL)]
    C --> D[Data Quality]
    D --> E[Data Analysis]
    E --> F[Power BI]
    F --> G[Business Insights]

    classDef red fill:#7F1D1D,stroke:#EF4444,color:#fff;
    class A,B,C,D,E,F,G red;
```

**Principais entregas:**

- Importação e tratamento de dados com Python.
- Consultas SQL para análise de indicadores.
- Validação de qualidade e consistência dos dados.
- Análise exploratória com Pandas e Matplotlib.
- Modelagem de dados e medidas DAX.
- Dashboard interativo com filtros.
- Documentação técnica e relatórios analíticos.

<div align="center">

<img src="https://raw.githubusercontent.com/regezxs/business-intelligence-sales-analysis/main/images/dashboard_overview.png" width="95%" alt="Dashboard de análise de vendas"/>

</div>

[![Repository](https://img.shields.io/badge/Explorar_projeto-DC2626?style=for-the-badge&logo=github&logoColor=white)](https://github.com/regezxs/business-intelligence-sales-analysis)

---

### Odontologia Sasaki | Database & Web System

![MySQL](https://img.shields.io/badge/MySQL-0D0D0D?style=flat-square&logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-0D0D0D?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-0D0D0D?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-0D0D0D?style=flat-square&logo=javascript&logoColor=white)

Projeto acadêmico voltado à organização e informatização dos processos de uma clínica odontológica.

**Principais entregas:**

- Levantamento de requisitos.
- Diagrama Entidade-Relacionamento (DER).
- Modelagem conceitual, lógica e física.
- Dicionário de dados.
- Banco de dados relacional.
- Desenvolvimento de interface web.
- Organização de informações de pacientes, funcionários, agendamentos e atendimentos.

**Competências aplicadas:** análise de sistemas, engenharia de requisitos, SQL, documentação técnica e trabalho em equipe.

---

### Beija-Flores Solidários | Web Development

Projeto de desenvolvimento web voltado à divulgação de iniciativas sociais e projetos solidários.

**Principais entregas:**

- Desenvolvimento de páginas institucionais.
- Estruturação de conteúdo com HTML5.
- Estilização com CSS3.
- Interatividade com JavaScript.
- Aplicação de conceitos de acessibilidade e usabilidade.

---

### Outros projetos e iniciativas

| Projeto | Área de atuação |
| :--- | :--- |
| ECO PAPER | ESG, digitalização e melhoria de processos |
| AgroTech | Scrum, análise de negócios e prototipação |
| Democracia Corinthiana | Desenvolvimento web |
| TI Descomplicada | Comunicação e educação tecnológica |
| WECTI | Tecnologia, organização e comunicação |

[Explore todos os meus repositórios](https://github.com/regezxs?tab=repositories)

---

## `04 > TECHNOLOGY.STACK`

<div align="center">

### Linguagens de programação e desenvolvimento web

<img src="https://skillicons.dev/icons?i=python,java,c,js,html,css&theme=dark"/>

### Back-end, APIs e banco de dados

<img src="https://skillicons.dev/icons?i=fastapi,mysql,postgres,postman&theme=dark"/>

### Infraestrutura, observabilidade e integração contínua

<img src="https://skillicons.dev/icons?i=linux,ubuntu,bash,docker,prometheus,grafana,githubactions&theme=dark"/>

![WSL2](https://img.shields.io/badge/WSL2-7F1D1D?style=for-the-badge)
![Alertmanager](https://img.shields.io/badge/Alertmanager-7F1D1D?style=for-the-badge&logo=prometheus&logoColor=white)
![Discord Webhooks](https://img.shields.io/badge/Discord_Webhooks-7F1D1D?style=for-the-badge&logo=discord&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-7F1D1D?style=for-the-badge&logo=docker&logoColor=white)

### Versionamento e ambientes de desenvolvimento

<img src="https://skillicons.dev/icons?i=git,github,vscode,idea&theme=dark"/>

### Dados e Business Intelligence

![Power BI](https://img.shields.io/badge/Power_BI-0D0D0D?style=for-the-badge&logo=powerbi&logoColor=F2C811)
![Excel](https://img.shields.io/badge/Excel-0D0D0D?style=for-the-badge&logo=microsoftexcel&logoColor=21A366)
![Pandas](https://img.shields.io/badge/Pandas-0D0D0D?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-0D0D0D?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-0D0D0D?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-0D0D0D?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-0D0D0D?style=for-the-badge)
![SQL](https://img.shields.io/badge/SQL-0D0D0D?style=for-the-badge)

### Frameworks e ferramentas complementares

![Swagger](https://img.shields.io/badge/Swagger-0D0D0D?style=for-the-badge&logo=swagger&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-0D0D0D?style=for-the-badge&logo=pydantic&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-0D0D0D?style=for-the-badge)
![Uvicorn](https://img.shields.io/badge/Uvicorn-0D0D0D?style=for-the-badge)
![JSON](https://img.shields.io/badge/JSON-0D0D0D?style=for-the-badge&logo=json&logoColor=white)

### Design, documentação e modelagem

<img src="https://skillicons.dev/icons?i=figma,md&theme=dark"/>

![Canva](https://img.shields.io/badge/Canva-0D0D0D?style=for-the-badge&logo=canva&logoColor=white)
![BRModelo](https://img.shields.io/badge/BRModelo-0D0D0D?style=for-the-badge)
![UML](https://img.shields.io/badge/UML-0D0D0D?style=for-the-badge)
![C4 Model](https://img.shields.io/badge/C4_Model-0D0D0D?style=for-the-badge)
![Scrum](https://img.shields.io/badge/Scrum-0D0D0D?style=for-the-badge)

</div>

---

## `05 > TECHNICAL.CAPABILITIES`

| Área | Conhecimentos e aplicações |
| :--- | :--- |
| Data Analytics | ETL, análise exploratória, qualidade de dados, estatística e indicadores |
| Business Intelligence | Power BI, DAX, dashboards, KPIs e modelagem de dados |
| Database | PostgreSQL, MySQL, SQL, JOINs, agregações, DDL, DML, transações e DER |
| Back-end | Python, FastAPI, Pydantic, APIs REST e integração com bancos de dados |
| Front-end | HTML5, CSS3, JavaScript e integração com APIs |
| API Integration | JSON, HTTP, status codes, Postman, Swagger webhooks, cache e backoff |
| IT Support | Troubleshooting, registro de chamados, análise de ocorrências e documentação |
| Infrastructure | Linux/WSL2, Docker Compose, TCP/IP, DNS, DHCP e fundamentos de redes |
| Observability | Prometheus, PromQL, Grafana, métricas e alertas |
| Incident Management | Alertmanager, webhooks, classificação de severidade, investigação e recuperação |
| Continuous Integration | GitHub Actions, unittest, validação de código e configurações |
| Cybersecurity | Segurança da informação, controle de acesso, proteção de credenciais e ISO 27001 |
| Artificial Intelligence | IA generativa, agentes autônomos, automação e validação de resultados |
| Software Engineering | Git, GitHub, requisitos, UML, C4 e documentação |
| Agile Methods | Scrum, Kanban, backlog e organização de demandas |

> Conhecimentos desenvolvidos por meio de projetos práticos, experiências profissionais, formação acadêmica e cursos complementares, em diferentes níveis de proficiência.

---

## `06 > PROFESSIONAL.EXPERIENCE`

### CREA-SP — Conselho Regional de Engenharia e Agronomia

**Jovem Aprendiz | 2025 – 2026**

- Atendimento e orientação ao público.
- Utilização de sistemas internos.
- Organização e atualização de informações.
- Controle de documentos, planilhas e relatórios.
- Apoio às rotinas operacionais e administrativas.

### Icomon Tecnologia

**Jovem Aprendiz | 2024 – 2025**

- Atendimento on-line e comunicação com clientes.
- Verificação de funcionamento de equipamentos.
- Apoio na identificação de ocorrências.
- Registro e acompanhamento de informações.
- Elaboração de planilhas de controle.

Essas experiências fortaleceram minha capacidade de compreender necessidades dos usuários, organizar informações e contribuir para a resolução de problemas.

---

## `07 > EDUCATION & CERTIFICATIONS`

### Formação acadêmica

**Análise e Desenvolvimento de Sistemas — UNICID**

Graduação em andamento.

Áreas de estudo: desenvolvimento de software, banco de dados, engenharia de software, estatística, análise de negócios e tecnologia.

### Cursos e certificações

| Instituição | Formação complementar |
| :--- | :--- |
| FIAP | Nano Course — Cybersecurity |
| FIAP | Nano Course — Agentes Autônomos (Agentic AI) |
| ENAP | Governança de Dados — 25h |
| ENAP | Uso de Dados Raciais — 20h |
| ENAP | Redes Complexas — 4h |

**Outros conhecimentos complementares:**

- Administração de bancos de dados.
- Desenvolvimento web com HTML, CSS e JavaScript.
- Ética na Era da Inteligência Artificial.
- Inteligência Artificial aplicada a dados.
- Inteligência Artificial para o Terceiro Setor.

---

## `08 > HOW.I.WORK`

```text
01. UNDERSTAND  → Compreender o problema e seu contexto.
02. INVESTIGATE → Analisar dados, evidências e requisitos.
03. DESIGN      → Estruturar uma solução.
04. DEVELOP     → Implementar e integrar.
05. VALIDATE    → Testar e verificar os resultados.
06. DOCUMENT    → Registrar decisões e aprendizados.
07. IMPROVE     → Identificar oportunidades de melhoria.
```

Acredito que uma boa solução tecnológica não depende apenas de código.

Depende de compreender o problema, investigar suas causas, validar resultados e comunicar informações de maneira clara.

Utilizo inteligência artificial como ferramenta de apoio ao aprendizado e à produtividade, mantendo a revisão crítica, a validação técnica e a responsabilidade sobre os resultados.

---

## `09 > GITHUB.TELEMETRY`

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=regezxs&show_icons=true&hide_border=true&bg_color=0D0D0D&title_color=FCA5A5&icon_color=EF4444&text_color=F5F5F7&rank_icon=github"/>

<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=regezxs&layout=compact&hide_border=true&bg_color=0D0D0D&title_color=FCA5A5&text_color=F5F5F7"/>

<br>

<img width="80%" src="https://streak-stats.demolab.com?user=regezxs&hide_border=true&background=0D0D0D&ring=EF4444&fire=FCA5A5&currStreakLabel=FCA5A5&sideLabels=F5F5F7&dates=BCAAAA&currStreakNum=FFFFFF&sideNums=FFFFFF"/>

<br>

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=regezxs&bg_color=0D0D0D&color=FCA5A5&line=EF4444&point=FFFFFF&area=true&hide_border=true"/>

</div>

---

## `10 > LEARNING.ROADMAP`

- [x] Modelagem de bancos de dados relacionais
- [x] Desenvolvimento de interfaces web
- [x] Consultas SQL e análise de informações
- [x] Análise exploratória de dados com Python
- [x] Desenvolvimento de dashboards em Power BI
- [x] Construção e integração de APIs REST
- [x] Desenvolvimento de sistema de chamados de TI
- [x] Versionamento e documentação de projetos
- [x] Testes unitários automatizados
- [ ] Aprofundamento em testes de integração
- [x] Docker e conteinerização
- [x] Monitoramento com Prometheus e Grafana
- [x] Alertas e gestão de incidentes
- [x] Persistência com PostgreSQL
- [ ] Cloud Computing
- [ ] Engenharia de Dados
- [x] Integração contínua com GitHub Actions
- [ ] Entrega e implantação contínuas (CD)
- [ ] Automação com agentes de Inteligência Artificial

---

## `11 > CAREER.OBJECTIVES`

Estou em busca de oportunidades que me permitam aplicar meus conhecimentos técnicos, contribuir com projetos reais e evoluir profissionalmente.

**Áreas de interesse profissional:**

- Análise de Dados
- Business Intelligence
- Análise de Sistemas
- Operações de TI e Infraestrutura
- Observabilidade e Monitoramento
- Suporte Técnico N1/N2
- Desenvolvimento de Software
- Banco de Dados
- Integração de Sistemas
- Automação e Inteligência Artificial

---

## `12 > ESTABLISH.CONNECTION`

<div align="center">

**Vamos conversar sobre tecnologia, dados, sistemas e novas oportunidades?**

<a href="https://www.linkedin.com/in/let%C3%ADcia-valentim-reges/">
<img src="https://img.shields.io/badge/LinkedIn-7F1D1D?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

<a href="mailto:leticiaregesvalentim@gmail.com">
<img src="https://img.shields.io/badge/Email-7F1D1D?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>

<a href="https://github.com/regezxs">
<img src="https://img.shields.io/badge/GitHub-7F1D1D?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<br><br>

<img src="https://komarev.com/ghpvc/?username=regezxs&label=PROFILE+VIEWS&color=DC2626&style=for-the-badge"/>

</div>

---

<div align="center">

```text
╔══════════════════════════════════════════════╗
║              SYSTEM STATUS                  ║
╠══════════════════════════════════════════════╣
║                                              ║
║  KNOWLEDGE ............. EXPANDING           ║
║  PROJECTS .............. ACTIVE              ║
║  CURIOSITY ............. UNLIMITED           ║
║  CAREER ................ IN PROGRESS         ║
║  NEXT CHALLENGE ........ LOADING             ║
║                                              ║
║  > Think. Analyze. Build. Improve.           ║
║                                              ║
╚══════════════════════════════════════════════╝
```

*"Faça o teu melhor na condição que você tem, enquanto você não tem condições melhores para fazer melhor ainda."*

**Built with curiosity, coffee and code. ❤️**

<img src="https://capsule-render.vercel.app/api?type=waving&height=130&color=0:0D0D0D,50:7F1D1D,100:DC2626&section=footer" width="100%"/>

</div>
