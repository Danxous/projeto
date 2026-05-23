# Módulo de Apresentações

> Gere apresentações PowerPoint inteligentes a partir de repositórios GitHub usando IA.

## Estrutura do Projeto

```
modulo-apresentacoes/
├── backend/     ← API FastAPI (Python 3.12)
└── frontend/    ← Interface React + TypeScript (Vite)
```

---

## Backend

### Pré-requisitos
- Python 3.12+
- (Opcional) Docker

### Configuração

```bash
cd backend
cp .env.example .env
# Preencha as chaves no .env
pip install -r requirements.txt
uvicorn app.main:app --reload
```

A API estará disponível em `http://localhost:8000`.  
Documentação interativa: `http://localhost:8000/docs`

### Com Docker

```bash
cd backend
docker compose up --build
```

### Rodar testes

```bash
cd backend
pytest
```

---

## Frontend

### Pré-requisitos
- Node.js 18+

### Configuração

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

A interface estará disponível em `http://localhost:5173`.

---

## Variáveis de ambiente

### Backend (`backend/.env`)

| Variável | Descrição |
|---|---|
| `ANTHROPIC_API_KEY` | Chave da API Anthropic (Claude) |
| `OPENAI_API_KEY` | Chave da API OpenAI (fallback) |
| `GITHUB_TOKEN` | Token de acesso ao GitHub |
| `ALLOWED_ORIGINS` | Origens permitidas pelo CORS |
| `LOCAL_STORAGE_PATH` | Pasta de saída dos arquivos .pptx |

### Frontend (`frontend/.env`)

| Variável | Descrição |
|---|---|
| `VITE_API_URL` | URL do backend (default: `http://localhost:8000`) |
