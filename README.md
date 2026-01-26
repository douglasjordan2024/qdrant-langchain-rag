# Vector Database com Qdrant

Projeto de estudo para aprender sobre banco de dados vetoriais utilizando o Qdrant.

## Tecnologias

- **Python** 3.10+
- **Qdrant** - Banco de dados vetorial
- **LangChain** - Framework para LLMs
- **OpenAI** - Embeddings e LLM
- **Sentence Transformers** - Modelos de embedding

## Pré-requisitos

- Python 3.10 a 3.12
- Docker e Docker Compose
- Poetry (gerenciador de dependências)
- Chave de API da OpenAI (para o exemplo 2)

## Instalação

1. Clone o repositório e instale as dependências:

```bash
poetry install
```

2. Inicie o Qdrant via Docker:

```bash
docker-compose up -d
```

3. Configure as variáveis de ambiente (para o exemplo 2):

```bash
cp .env.example .env
# Edite o arquivo .env e adicione sua OPENAI_API_KEY
```

## Exemplos

### Exemplo 1 - Básico

Demonstra operações básicas com o Qdrant:
- Conexão com o cliente
- Criação de coleção
- Inserção de vetores com payloads
- Busca por similaridade
- Filtros em payloads

### Exemplo 2 - RAG com LangChain

Implementação de um sistema RAG (Retrieval-Augmented Generation):
- Integração com OpenAI Embeddings
- Carregamento e chunking de documentos
- Armazenamento no Qdrant via LangChain
- Perguntas e respostas sobre o documento

## Estrutura

```
├── exemplo1.ipynb      # Exemplo básico com Qdrant
├── exemplo2.ipynb      # RAG com LangChain + OpenAI
├── base_de_dados.txt   # Documento de exemplo para RAG
├── docker-compose.yml  # Configuração do Qdrant
├── pyproject.toml      # Dependências do projeto
└── qdrant_storage/     # Dados persistidos do Qdrant
```

## Portas

- **6333** - API REST do Qdrant
- **6334** - gRPC do Qdrant
