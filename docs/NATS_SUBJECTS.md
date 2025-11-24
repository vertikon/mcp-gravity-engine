# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-gravity-engine.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-gravity-engine.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-gravity-engine.state.mcp.create` - Criação de novo MCP
- `mcp-gravity-engine.state.mcp.update` - Atualização de MCP existente
- `mcp-gravity-engine.state.mcp.delete` - Exclusão de MCP
- `mcp-gravity-engine.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-gravity-engine.state.events.>` - Todos os eventos de estado
- `mcp-gravity-engine.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-gravity-engine.state.events.template` - Eventos relacionados a templates
- `mcp-gravity-engine.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-gravity-engine.state.cache.invalidate` - Invalidação de cache
- `mcp-gravity-engine.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-gravity-engine.mcp.generate` - Geração de projeto MCP
- `mcp-gravity-engine.mcp.validate` - Validação de projeto MCP
- `mcp-gravity-engine.mcp.deploy` - Deploy de projeto MCP
- `mcp-gravity-engine.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-gravity-engine.mcp.handlers.>` - Todos os handlers MCP
- `mcp-gravity-engine.mcp.handlers.tools` - Handlers de tools
- `mcp-gravity-engine.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-gravity-engine.ai.chat` - Requisições de chat
- `mcp-gravity-engine.ai.rag` - Operações de RAG
- `mcp-gravity-engine.ai.memory` - Operações de memória
- `mcp-gravity-engine.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-gravity-engine.ai.models.>` - Operações com modelos
- `mcp-gravity-engine.ai.models.load` - Carregamento de modelo
- `mcp-gravity-engine.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-gravity-engine.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-gravity-engine.infrastructure.storage.>` - Operações de storage
- `mcp-gravity-engine.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-gravity-engine.services.orchestration.>` - Operações de orquestração
- `mcp-gravity-engine.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-gravity-engine.monitoring.metrics.>` - Publicação de métricas
- `mcp-gravity-engine.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-gravity-engine.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-gravity-engine.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-gravity-engine.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-gravity-engine.<componente>.<evento>` ou `mcp-gravity-engine.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-gravity-engine-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-gravity-engine.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-gravity-engine.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-gravity-engine.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-gravity-engine.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

