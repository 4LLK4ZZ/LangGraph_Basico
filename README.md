# Curso / Laboratório de LangGraph com Python 🚀

Este repositório contém uma série de exemplos práticos e implementações para aprender e dominar o **LangGraph**, uma biblioteca da LangChain voltada para a criação de aplicações estaduais (stateful) e multi-agentes baseadas em grafos utilizando LLMs.

Aqui você encontrará desde conceitos básicos de fluxos cíclicos até a integração com servidores MCP (Model Context Protocol) e modelos da OpenAI.

---

## 🛠️ Tecnologias Utilizadas

* **Python 3.10+**
* **LangGraph**: Para orquestração de agentes em estruturas de grafos.
* **LangChain / OpenAI**: Como provedores dos Modelos de Linguagem (LLMs).
* **MCP (Model Context Protocol)**: Para conexões avançadas de contexto.

---

## 📂 Estrutura do Repositório

O projeto está dividido em exemplos progressivos para facilitar o aprendizado:

| Arquivo / Diretório | Descrição |
| :--- | :--- |
| `exemplo1.py` | Introdução ao LangGraph. Criação do primeiro grafo simples (Nós e Arestas). |
| `exemplo1_grafo.py` | Script focado na visualização e exportação da estrutura do grafo em formato de imagem. |
| `exemplo2.py` | Implementação de gerenciamento de estado (**State**) e tomada de decisão condicional. |
| `exemplo3.py` | Desenvolvimento de um agente conversacional com memória de curto/longo prazo. |
| `example4.py` | Caso de uso avançado / Padrões de arquitetura multi-agente. |
| `mcp_server.py` | Integração do LangGraph com um servidor MCP para estender as capacidades das ferramentas. |
| `teste.py` | Script rápido para testes de conexões de API e validação de ambiente. |
| `langgraph.json` | Arquivo de configuração para o ecossistema ou CLI do LangGraph. |
| `requirements.txt` | Lista de dependências necessárias para rodar o projeto. |

---

## 🚀 Como Começar

### 1. Clonar o Repositório
```bash
git clone [https://github.com/4LLK4ZZ/seu-repositorio.git](https://github.com/4LLK4ZZ/seu-repositorio.git)
cd seu-repositorio
```

### 2. Configurar o Ambiente Virtual
```bash
python -m venv .venv
```

# Ativar a Venv No Linux/macOS:
```bash
source .venv/bin/activate
```

# Ativar a Venv No Windows (Prompt de Comando):
```bash
.venv\Scripts\activate
```

### 3. Instalar as dependências
```bash
pip install -r requirements.txt
```
### 4 Configurar as Variáveis de Ambiente
## Crie um arquivo .env na raiz do projeto e adicione suas credenciais (ajuste conforme os modelos que usar):
```bash
OPENAI_API_KEY=sua_chave_aqui
```

📊 Visualização de Grafos

Uma das grandes vantagens do LangGraph é a capacidade de gerar diagramas dos fluxos criados. O arquivo grafo_exemplo1.png é um exemplo de fluxo gerado automaticamente pelo código, permitindo visualizar a lógica dos agentes antes mesmo de executá-los.
