# 🤖 Agent Task Manager: Agente de IA Integrado ao Trello

![Status do Projeto](https://img.shields.io/badge/Status-Conclu%C3%ADdo-green)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Google ADK](https://img.shields.io/badge/Google_ADK-Agent_Framework-4285F4?logo=google&logoColor=white)
![Gemini](https://img.shields.io/badge/Model-Gemini_3.5_Flash-8E75B2?logo=googlegemini&logoColor=white)
![Trello API](https://img.shields.io/badge/Trello_API-py--trello-0052CC?logo=trello&logoColor=white)

## 📌 Apresentação do Projeto

O **Agent Task Manager** é um agente conversacional inteligente desenvolvido com o **Google Agent Development Kit (ADK)** e o modelo **Gemini**, integrado diretamente à **API do Trello**.

Seu objetivo é atuar como um assistente pessoal de produtividade: por meio de linguagem natural, o usuário planeja suas atividades do dia, cria cards com prazos, consulta pendências e movimenta tarefas entre as etapas de um quadro Kanban sem precisar sair da conversa.

---

## ✨ Principais Funcionalidades

O agente (`root_agent`) opera de forma proativa — iniciando o diálogo com a data atual e guiando o registro das atividades diárias — utilizando quatro ferramentas (*tools*) customizadas em Python:

- **🕒 Contexto Temporal Automático (`get_temporal_context`)**  
  Obtém a data e o horário atuais do sistema para contextualizar o planejamento do dia e definir prazos de entrega coerentes.

- **➕ Criação de Tarefas no Trello (`adicionar_tarefa`)**  
  Cria novos cards automaticamente na lista **A Fazer / To Do** do quadro, preenchendo título, descrição da atividade e data de vencimento (`due_date`).

- **📋 Listagem e Filtro por Status (`listar_tarefas`)**  
  Consulta os cards existentes no quadro, permitindo visualizar **todas** as tarefas ou filtrar especificamente por etapa do Kanban:
  - `a fazer` (*A Fazer / To Do*)
  - `em andamento` (*Em Andamento / Doing*)
  - `concluido` (*Concluído / Done*)

- **🔄 Movimentação no Kanban (`mudar_status_tarefa`)**  
  Localiza um card pelo nome em qualquer lista do quadro e altera seu status movendo-o entre as colunas (**A Fazer** → **Em Andamento** → **Concluído**), retornando a confirmação da transição.

---

## 🏗️ Fluxo de Funcionamento

```text
[Usuário (Web UI / Terminal)] ──> [Google ADK + Gemini] ──> [Tools em Python] ──> [API do Trello (Kanban)]
```

1. O usuário interage em linguagem natural pela interface web do ADK ou pelo terminal.
2. O modelo **Gemini** interpreta a intenção e decide qual *tool* acionar e com quais parâmetros.
3. As funções em Python autenticam no Trello via `TrelloClient` (`py-trello`) e executam a operação no quadro.
4. O agente responde ao usuário confirmando a ação realizada ou apresentando as tarefas encontradas.

---

## 📂 Estrutura do Projeto

```text
agentTrello_project/
├── agenttaskmanager/
│   ├── __init__.py          # Inicialização do pacote do agente para descoberta pelo ADK
│   ├── agent.py             # Definição do root_agent, instruções e tools do Trello
│   ├── .env                 # Variáveis de ambiente e chaves de API (ignorado pelo Git)
│   └── .gitignore
├── requirements.txt         # Dependências Python do projeto
└── README.md                # Documentação do projeto
```

---

## ⚙️ Pré-requisitos e Configuração

### 1. Ambiente Virtual e Dependências

Na raiz de `agentTrello_project`:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Variáveis de Ambiente (`.env`)

Configure o arquivo `agenttaskmanager/.env` com suas credenciais do Google AI Studio e do Trello:

```env
GOOGLE_API_KEY="sua_chave_do_gemini"
TRELLO_API_KEY="sua_api_key_do_trello"
TRELLO_API_SECRET="seu_api_secret_do_trello"
TRELLO_TOKEN="seu_token_do_trello"
```

### 3. Quadro no Trello

Certifique-se de possuir o quadro configurado na sua conta do Trello contendo as listas padrão do fluxo Kanban:
- `A FAZER` (ou `TO DO`)
- `EM ANDAMENTO` (ou `DOING`)
- `CONCLUÍDO` (ou `DONE`)

---

## 🚀 Como Executar

A partir da pasta `agentTrello_project` (pasta pai de `agenttaskmanager`):

- **Interface Web Interativa (ADK Dev UI):**
  ```powershell
  python -m google.adk.cli web --reload_agents
  ```
  Em seguida, acesse `http://127.0.0.1:8000` no navegador e selecione o agente **`agenttaskmanager`**.

- **Execução Direta no Terminal:**
  ```powershell
  python -m google.adk.cli run agenttaskmanager
  ```
  *(Para encerrar a execução local, utilize `Ctrl + C` ou digite `exit` no modo terminal).*
