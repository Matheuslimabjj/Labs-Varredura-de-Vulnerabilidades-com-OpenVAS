# 🔍 Lab: Varredura de Vulnerabilidades com OpenVAS

![OpenVAS](https://img.shields.io/badge/OpenVAS-26.7.0-green?style=for-the-badge&logo=gnubash&logoColor=white)
![TryHackMe](https://img.shields.io/badge/TryHackMe-Lab-red?style=for-the-badge&logo=tryhackme&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge)

---

## 📋 Sobre o Lab

Este laboratório foi realizado na plataforma **TryHackMe** e explora o uso do **OpenVAS (Open Vulnerability Assessment System)**, uma das ferramentas de varredura de vulnerabilidades mais completas disponíveis no ecossistema de segurança ofensiva e defensiva.

O OpenVAS é mantido pela **Greenbone Networks** e é capaz de realizar varreduras autenticadas e não autenticadas, identificando falhas de configuração, softwares desatualizados, patches ausentes e serviços expostos em hosts e aplicações web.

---

## 🎯 Objetivos

| # | Objetivo |
|---|----------|
| 1 | Acessar o dashboard web do Greenbone Security Assistant (GSA) |
| 2 | Criar e configurar um alvo (Target) de varredura |
| 3 | Criar e executar uma tarefa de scan (Task) |
| 4 | Analisar relatórios de vulnerabilidades encontradas |
| 5 | Identificar CVEs e NVTs associados aos resultados |

---

## 🏗️ Arquitetura do Lab

```
┌─────────────────────────────────────────────────┐
│                   VM TryHackMe                  │
│                                                 │
│  ┌─────────────────────┐                        │
│  │  Greenbone Security │◄── http://127.0.0.1:9392│
│  │  Assistant (GSA)    │                        │
│  └────────┬────────────┘                        │
│           │                                     │
│           ▼                                     │
│  ┌─────────────────────┐                        │
│  │  OpenVAS / GVM      │                        │
│  │  (Scanner Engine)   │                        │
│  └────────┬────────────┘                        │
│           │                                     │
│    ┌──────┴──────┐                              │
│    ▼             ▼                              │
│  MyTarget     SecondTarget                      │
│  (pré-scan)   10.66.146.69                      │
└─────────────────────────────────────────────────┘
```

---

## 🛠️ Passo a Passo

### Tarefa 1 — Acessar o OpenVAS

O OpenVAS já estava em execução na VM. O acesso ao dashboard foi feito via navegador:

```
http://127.0.0.1:9392
```

Credenciais padrão utilizadas:

```
Usuário: admin
Senha:   admin
```

> ⚠️ **Nota de segurança:** A interface exibiu um aviso de **"Connection unencrypted"**, indicando que a comunicação não está protegida por TLS. Em ambientes de produção, é obrigatório configurar um certificado HTTPS.

![Tela de login do OpenVAS](Screenshots/01_login.png)

---

### Tarefa 2 — Dashboard Principal

Após o login, o dashboard exibiu um aviso de sincronização de feeds (`Feed is currently syncing`). Durante esse processo, os scans ficam indisponíveis.

O dashboard **Overview** apresenta gráficos de:
- **Tasks by Severity Class** — classificação das tarefas por severidade
- **Tasks by Status** — status de execução (Done, New, Running…)
- **NVTs by Severity Class** — distribuição dos testes de vulnerabilidade disponíveis (169.731 NVTs carregados)
- **CVEs by Creation Time** — linha do tempo de CVEs registradas

![Dashboard com feed sincronizando e gráficos de visão geral](Screenshots/02_dashboard.png)

---

### Tarefa 3 — Criando um Alvo (Target)

Naveguei até **Configuration > Targets** e cliquei no ícone **"+"** para adicionar um novo alvo.

Dados configurados:

| Campo | Valor |
|-------|-------|
| Name | `SecondTarget` |
| Hosts | `10.66.146.69` |
| Port List | All IANA assigned TCP |

Após salvar, a lista de targets exibiu os dois alvos registrados:

| Nome | IP |
|------|----|
| MyTask | 10.82.73.204 |
| SecondTarget | 10.66.146.69 |

![Tela de Targets com dois alvos cadastrados](Screenshots/03_targets.png)

---

### Tarefa 4 — Criando e Executando uma Tarefa (Task)

Naveguei até **Scans > Tasks**, cliquei em **"+"** e selecionei **New Task**.

Configurações da tarefa:

| Campo | Valor |
|-------|-------|
| Task Name | `SecondTask` |
| Target | SecondTarget |
| Scan Config | Padrão (Full and Fast) |

![Configuração da Task MyTarget](Screenshots/04_task_mytarget.png)

Após salvar, a tarefa apareceu com status **New** na lista. A varredura foi iniciada pelo botão **Run**.

> ⏱️ **Importante:** Scans completos levam entre 20 e 25 minutos e exigem conexão com a internet para sincronização dos feeds. No ambiente do lab, utilizamos o scan pré-gerado **MyTarget** para análise dos resultados.

![Lista de Tasks com MyTarget e SecondTask](Screenshots/05_tasks_list.png)

![Lista de Tasks — visão complementar](Screenshots/06_tasks_list2.png)

---

### Tarefa 5 — Visualizando Relatórios

Acessei **Scans > Reports** e abri o relatório do scan `MyTarget`.

**Sumário do Relatório:**

| Campo | Detalhe |
|-------|---------|
| Task | MyTarget |
| Data do Scan | Wed, Dec 10, 2025 — 5:19 PM UTC |
| Duração | 0:27 h |
| Status | Done |
| Total de Resultados | 7 de 77 (filtro aplicado: min_qod=70) |
| Severidade Geral | **6.4 — Medium** |
| Critical | 0 |
| High | 0 |
| Medium | 4 |
| Low | 3 |
| Log | 28 |

![Lista de relatórios disponíveis](Screenshots/07_reports.png)

![Detalhe do relatório com abas Results, Hosts, Ports, CVEs](Screenshots/08_report_detail.png)

---

### Tarefa 6 — Análise de Vulnerabilidade: phpinfo() Output Reporting (HTTP)

Na aba **Security Information > NVTs**, identifiquei o NVT:

**`phpinfo() Output Reporting (HTTP)`**

| Campo | Detalhe |
|-------|---------|
| NVT ID | 1.3.6.1.4.1.25623.1.0.11229 |
| CVSS Base Score | **5.3 (Medium)** |
| CVSS Vector | CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N |
| CVSS Origin | NVD |
| Quality of Detection | 80% (remote_banner) |

**Descrição do risco:**

Tutoriais de instalação do PHP frequentemente instruem o desenvolvedor a criar um arquivo `phpinfo.php` para verificar configurações. Esse arquivo frequentemente é esquecido no diretório público do servidor web, expondo informações sensíveis sobre a instalação do servidor — como versão do PHP, módulos carregados, configurações do sistema operacional e variáveis de ambiente.

**CVEs associadas:**
- CVE-2008-0149 — TUTOS
- CVE-2023-49282, CVE-2023-49283 — Microsoft Graph PHP SDK
- CVE-2024-10486 — Google for WooCommerce plugin (WordPress)

![Página de detalhes do NVT com scoring CVSS](Screenshots/09_nvt_phpinfo.png)

---

## 📚 Conceitos Aprendidos

| Conceito | Descrição |
|----------|-----------|
| **OpenVAS / GVM** | Framework open source de gestão de vulnerabilidades mantido pela Greenbone |
| **NVT (Network Vulnerability Test)** | Testes individuais de vulnerabilidade executados pelo scanner |
| **CVE** | Common Vulnerabilities and Exposures — identificadores públicos de vulnerabilidades conhecidas |
| **CVSS** | Common Vulnerability Scoring System — métrica padronizada de severidade (0 a 10) |
| **Target** | Definição do host ou range de IPs que será varrido |
| **Task** | Configuração de uma varredura associando alvo, scanner e configuração de scan |
| **Feed Sync** | Sincronização da base de dados de NVTs e CVEs com os servidores da Greenbone |
| **QoD (Quality of Detection)** | Índice de confiabilidade na detecção de uma vulnerabilidade (0–100%) |
| **Scan não autenticado** | Varredura externa sem credenciais — identifica serviços e banners expostos |

---

## 🔐 Boas Práticas de Segurança Observadas no Lab

- Remover arquivos `phpinfo.php` de ambientes de produção após uso em diagnóstico
- Configurar TLS/HTTPS no Greenbone Security Assistant antes de expor em rede
- Alterar as credenciais padrão `admin:admin` imediatamente após instalação
- Aplicar filtros de severidade e QoD mínimo nos relatórios para reduzir falsos positivos
- Revisar regularmente os relatórios de CVEs para acompanhar novas exposições

---

## 🧰 Tecnologias Utilizadas

![OpenVAS](https://img.shields.io/badge/OpenVAS-Community%20Edition-green?style=flat-square)
![Greenbone](https://img.shields.io/badge/Greenbone-Security%20Assistant-darkgreen?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-orange?style=flat-square&logo=ubuntu)
![TryHackMe](https://img.shields.io/badge/TryHackMe-Platform-red?style=flat-square)

---

## 👤 Autor

**Matheus** — Em transição para TI | AWS Re/Start | Escola da Nuvem

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Conectar-blue?style=flat-square&logo=linkedin)](https://linkedin.com/in/seu-perfil)
[![GitHub](https://img.shields.io/badge/GitHub-Portfólio-black?style=flat-square&logo=github)](https://github.com/Matheuslimabjj)
