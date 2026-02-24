# Plano de Melhoria — Segurança + Qualidade de Código

## Contexto

O projeto possui segredos expostos no histórico Git e código com deprecation warnings e sem tratamento de erros. Este plano corrige as questões de segurança e melhora a qualidade dos notebooks.

---

## Fase 1 — Segurança e Higiene do Repositório

### 1.1 Remover `.env` do tracking Git
- `.env` contém `OPENAI_API_KEY` real e foi commitado no histórico
- `.gitignore` já lista `.env`, mas o arquivo foi adicionado antes do ignore
- **Ação:** `git rm --cached .env`
- **Ação:** Orientar o usuário a rotacionar a chave OpenAI

### 1.2 Remover `qdrant_storage/` do tracking Git
- Dados binários do Qdrant (~100MB+) estão no repositório
- `.gitignore` já lista `qdrant_storage/`, mas dados foram commitados antes
- **Ação:** `git rm -r --cached qdrant_storage/`

### 1.3 Commit de limpeza
- Fazer um commit removendo esses arquivos do tracking
- Os arquivos continuam existindo localmente, apenas saem do Git

**Arquivos modificados:** nenhum arquivo editado, apenas remoção do index Git

---

## Fase 2 — Qualidade de Código nos Notebooks

### 2.1 `exemplo2.ipynb` — Corrigir deprecation warning
- **Arquivo:** `exemplo2.ipynb`
- **Problema:** `qa.run(query)` está deprecated desde LangChain 0.1.0
- **Correção:** Substituir por `qa.invoke({"query": query})` nas 4 células de query (cells `52cfab3e`, `0f3bbdbc`, `395dc740`, `6ebdf50f`)
- O retorno muda de string para dict, acessar via `result["result"]`

Antes:
```python
result = qa.run(query)
print(result)
```

Depois:
```python
result = qa.invoke({"query": query})
print(result["result"])
```

### 2.2 `exemplo1.ipynb` — Adicionar tratamento de conexão
- **Arquivo:** `exemplo1.ipynb`
- **Célula:** `67b1151b` (conexão ao Qdrant)
- Adicionar try/except na conexão com mensagem orientando a verificar se o container está rodando

Antes:
```python
client = QdrantClient(host="localhost", port=6333)
```

Depois:
```python
try:
    client = QdrantClient(host="localhost", port=6333)
    client.get_collections()  # testa a conexão
    print("Conectado ao Qdrant com sucesso!")
except Exception as e:
    print(f"Erro ao conectar ao Qdrant: {e}")
    print("Verifique se o container está rodando: docker-compose up -d")
```

### 2.3 `exemplo2.ipynb` — Adicionar tratamento de conexão e validação de env
- **Arquivo:** `exemplo2.ipynb`
- **Célula:** `2306fb2e` (conexão) — mesmo padrão do exemplo1
- **Célula:** `72d544bf` (load_dotenv + embeddings) — validar se a chave existe

Antes:
```python
load_dotenv()
embeddings = OpenAIEmbeddings(model="text-embedding-ada-002")
```

Depois:
```python
load_dotenv()

if not os.getenv("OPENAI_API_KEY"):
    raise ValueError(
        "OPENAI_API_KEY não encontrada. "
        "Copie .env.exemplo para .env e configure sua chave: cp .env.exemplo .env"
    )

embeddings = OpenAIEmbeddings(model="text-embedding-ada-002")
```

### 2.4 `exemplo1.ipynb` — Tratar recriação de coleção
- **Célula:** `a7ea2319` (create_collection)
- Se a coleção já existe, `create_collection` lança exceção na re-execução

Antes:
```python
client.create_collection(
    collection_name="exemplo1",
    vectors_config=VectorParams(size=4, distance=Distance.DOT),
)
```

Depois:
```python
collection_name = "exemplo1"

if not client.collection_exists(collection_name):
    client.create_collection(
        collection_name=collection_name,
        vectors_config=VectorParams(size=4, distance=Distance.DOT),
    )
    print(f"Coleção '{collection_name}' criada!")
else:
    print(f"Coleção '{collection_name}' já existe, pulando criação.")
```

### 2.5 `exemplo2.ipynb` — Tratar recriação de coleção (mesmo padrão)
- **Célula:** `3bb0169a` — aplicar mesmo padrão do 2.4 para `"openai_collection"`

---

## Arquivos Modificados

| Arquivo | Alteração |
|---------|-----------|
| Git index | `git rm --cached .env` e `git rm -r --cached qdrant_storage/` |
| `exemplo1.ipynb` | Células `67b1151b` e `a7ea2319` — conexão + coleção |
| `exemplo2.ipynb` | Células `2306fb2e`, `3bb0169a`, `72d544bf`, `52cfab3e`, `0f3bbdbc`, `395dc740`, `6ebdf50f` |

---

## Verificação

1. `git status` — confirmar que `.env` e `qdrant_storage/` não estão mais tracked
2. Os arquivos `.env` e `qdrant_storage/` continuam existindo localmente
3. Reiniciar kernel e executar `exemplo1.ipynb` do zero — deve funcionar
4. Reiniciar kernel e executar `exemplo2.ipynb` do zero — sem deprecation warnings
5. Testar sem `.env` — deve mostrar mensagem clara sobre a chave
6. Testar sem Qdrant rodando — deve mostrar mensagem sobre docker-compose
