# 📋 Lico — Gerenciador de Licitações

![Status](https://img.shields.io/badge/Status-Em_Desenvolvimento-blue)
![Instituição](https://img.shields.io/badge/CEFET--MG-Campus_Timóteo-green)
![Docker](https://img.shields.io/badge/Deploy-Docker-2496ED?logo=docker&logoColor=white)
![Licença](https://img.shields.io/badge/Licença-Acadêmica-lightgrey)

Aplicação web responsiva voltada para a **gestão de licitações públicas** de microempresas (com foco inicial no varejo de equipamentos e suprimentos de informática). O **Lico** centraliza a busca de editais no **Portal Nacional de Contratações Públicas (PNCP)**, o acompanhamento visual das etapas em um **quadro Kanban**, o controle de validade de **certidões e documentos da empresa** e o histórico completo de participações[cite: 10].

---

## 🎯 Problema e Motivação

Microempresas que vendem para órgãos públicos costumam gerenciar licitações de forma manual — buscando editais em dezenas de portais municipais/federais e controlando prazos e certidões em planilhas[cite: 8, 10]. Isso gera alto gasto de tempo operacional e risco de perder disputas ou enviar propostas com documentação vencida[cite: 9, 10].

O **Lico** resolve esse gargalo reunindo todo o fluxo de trabalho em uma única interface acessível tanto pelo notebook quanto pelo celular[cite: 10, 18]:

- **Busca unificada** via integração direta com a API oficial do PNCP[cite: 10].
- **Fluxo visual em Kanban** com etapas fixas alinhadas ao processo real de licitação[cite: 10, 14].
- **Alertas automáticos de vencimento** para certidões fiscais, trabalhistas e demais documentos da empresa[cite: 10, 15].
- **Rastreabilidade total**, impedindo a exclusão acidental de licitações ou documentos históricos[cite: 14, 15].

---

## ✨ Principais Funcionalidades

| Código | Funcionalidade | Descrição |
| :--- | :--- | :--- |
| **UC-01** | **Autenticação Segura (2FA)** | Login com e-mail, senha (armazenada com hash + sal) e código de verificação em duas etapas (via e-mail ou app autenticador)[cite: 12, 14, 16]. |
| **UC-02** | **Busca de Licitações (PNCP)** | Consulta à API do PNCP com filtros combináveis (palavras-chave, ano, nº do processo, nº do edital e situação) e importação direta para o Kanban[cite: 12, 15]. |
| **UC-03** | **Quadro Kanban de Licitações** | Acompanhamento das oportunidades nas etapas: *Em Análise*, *Preparando Proposta*, *Proposta Enviada*, *Em Disputa* e *Resultado*, com registro automático de data/hora de cada movimentação[cite: 12, 14]. |
| **UC-04** | **Documentos da Licitação** | Upload, visualização e gerenciamento de editais, propostas comerciais e ordens de compra (PDF, DOC/DOCX, XLS/XLSX, JPG, PNG até 20 MB)[cite: 12, 14, 21]. |
| **UC-05** | **Documentos da Empresa** | Controle de certidões com cálculo automático de status: **Válido** (> 30 dias), **A vencer** (≤ 30 dias) e **Vencido**, com bloqueio preventivo ao enviar propostas com pendências[cite: 12, 15]. |
| **UC-06** | **Histórico Completo** | Consulta de todas as licitações (ativas e arquivadas) e seus anexos. Licitações arquivadas tornam-se somente leitura e nunca são apagadas[cite: 12, 14]. |
| **UC-07** | **Visão Geral (Dashboard)** | Painel inicial com indicadores por etapa do Kanban, alertas de documentos próximos do vencimento/vencidos e lista das próximas disputas nos próximos 7 dias[cite: 12, 15]. |

---

## 🔄 Fluxo do Quadro Kanban

Toda licitação importada do PNCP entra automaticamente na primeira coluna e percorre as seguintes etapas:

```text
[ Em Análise ] ──▶ [ Preparando Proposta ] ──▶ [ Proposta Enviada ] ──▶ [ Em Disputa ] ──▶ [ Resultado ]
