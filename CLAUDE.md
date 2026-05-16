# Agent Worker Service - CLAUDE.md

## Stack Tecnológica
- **Core:** Python 3.11+ (assíncrono)
- **IA & Agentes:** CrewAI (exclusivamente dentro deste serviço)
- **Banco de Dados:** PostgreSQL + extensão `pgvector` (esquema isolado `agent_schema`)
- **Storage:** AWS S3 (via Floci em dev, boto3 SDK)
- **Mensageria:** RabbitMQ (consumo assíncrono)
- **Cache:** Valkey para status de processamento
- **Formatação:** `black` e `isort`

## Responsabilidades
- Consumir fila `candidatos.novos` do RabbitMQ
- Baixar currículos do S3 (Floci)
- Executar busca vetorial no `pgvector` (operador `<=>`)
- Orquestrar pipeline CrewAI com 3 agentes:
  1. **Gatekeeper Agent:** Sanitização contra Indirect Prompt Injection
  2. **RAG Specialist Agent:** Query SQL com `<=>` no pgvector
  3. **Artifact Writer Agent:** Consolidação no schema Pydantic
- Salvar status no Valkey

## Comandos de Desenvolvimento

### Instalar dependências
```bash
pip install -r requirements.txt
```

### Rodar worker
```bash
python -m app.worker
```

### Rodar testes
```bash
pytest -v
```

### Formatar código
```bash
black app/ tests/
isort app/ tests/
```

## Schema de Saída Obrigatório
```python
from pydantic import BaseModel, Field
from typing import List, Dict

class ResultadoProcessoSeletivo(BaseModel):
    tentativa_injection: bool
    justificativa_seguranca: str
    candidato_aprovado_na_triagem: bool
    desafio_codigo_customizado: str
    roteiro_recrutador: List[Dict[str, str]]
    guia_estudos_candidato: str
```

## Regras de Code Style
- Funções entre 4 e 20 linhas
- Arquivos com menos de 500 linhas
- Nomes específicos (evite sufixos genéricos)
- Tipagem estrita (proibido `any`)
- Early returns, máximo 2 níveis de indentação
- Exceções semânticas com valor ofensivo
- Preservar comentários existentes
- Docstrings em funções públicas
- Encapsular `boto3` e `crewai` atrás de adapters de propriedade do projeto