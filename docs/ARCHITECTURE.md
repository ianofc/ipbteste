# Arquitetura Técnica — ipbteste

> **Versão:** `1.0.0` | **Stack Principal:** `Python`

## 1. Visão Topológica

```mermaid
flowchart TB
    USER["Usuário / Cliente / API"]
    subgraph CORE["ipbteste (Python)"]
        backend["backend (3 arq.)"]
        frontend["frontend (3 arq.)"]
    end
    USER --> backend
    backend --> frontend
    subgraph INFRA["Dados, Mensageria & IA"]
        SQLITE["SQLite Local Store"]
    end
    frontend -.-> SQLITE
```

## 2. Responsabilidade dos Módulos

### `backend/`
- **Arquivos mapeados:** 3
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `backend`

### `frontend/`
- **Arquivos mapeados:** 3
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `frontend`

## 3. Superfícies de Integração

- **Rotas HTTP mapeadas:** 0
- **Subcomandos CLI mapeados:** 0
- **Variáveis de ambiente detectadas:** 0

*Mantido pelo Agente CLIO (`Pantheon IO · penta-spec-cli`).*
