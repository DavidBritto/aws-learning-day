# Design

> Describe **how** to implement technically. Keep the 6 fixed sections.

## 1. Overview

Arquitectura AWS serverless compuesta por un agente Bedrock (`SchoolGuideAgent`), una API HTTP (`ChatbotApi`), dos funciones Lambda (`AgentInvokerFunction`, `BucketCleanupFunction`), un trigger de limpieza (`BucketCleanup`), un rol IAM de Knowledge Base (`KnowledgeBaseRole`) y un bucket S3 de documentos escolares (`SchoolDocumentsBucket`).

El alcance de este diseño se limita a los recursos y conexiones visibles en el diagrama de arquitectura. No describe lógica de negocio, payloads ni integraciones no dibujadas.

## 2. Architecture

Decisiones de alto nivel derivadas del diagrama:

- **Patrón serverless (API):** `ChatbotApi` expone una ruta POST e invoca `AgentInvokerFunction` mediante integración API Gateway → Lambda, habilitada por `ApiGatewayLambdaPermission`.
- **Patrón event-driven (limpieza):** `BucketCleanup` (trigger EventBridge) dispara `BucketCleanupFunction`, que interactúa con `SchoolDocumentsBucket`.
- **Acceso a S3 (Knowledge Base):** `KnowledgeBaseRole` está asociado a `SchoolDocumentsBucket` (permisos IAM; sin flujo de datos dibujado).
- **Bedrock Agent aislado:** `SchoolGuideAgent` con su rol `BedrockIamRole` aparece como componente propio, sin conexiones dibujadas hacia la API, las Lambdas ni el bucket.

Bloques de la arquitectura:

- `SchoolGuideAgent` — agente Bedrock con rol IAM dedicado
- `ChatbotApi` — API Gateway HTTP con integración Lambda
- `AgentInvokerFunction` — Lambda invocada por la API
- `BucketCleanup` — regla/trigger que dispara la limpieza
- `BucketCleanupFunction` — Lambda que actúa sobre el bucket
- `KnowledgeBaseRole` — rol IAM con acceso al bucket de documentos
- `SchoolDocumentsBucket` — almacenamiento S3 de documentos escolares

## 3. Components

| Component | Responsibility |
|-----------|----------------|
| SchoolGuideAgent | Agente Bedrock con rol IAM dedicado (`BedrockIamRole`) |
| ChatbotApi | API HTTP con ruta POST, integración, stage y permiso Lambda |
| AgentInvokerFunction | Función Lambda invocada por la API |
| BucketCleanup | Regla/trigger que dispara la limpieza |
| BucketCleanupFunction | Función Lambda que actúa sobre el bucket |
| KnowledgeBaseRole | Rol IAM con acceso al bucket de documentos |
| SchoolDocumentsBucket | Almacenamiento S3 de documentos escolares |

### Recursos internos por bloque

**SchoolGuideAgent**

- `BedrockIamRole`
- `SchoolGuideAgent`

**ChatbotApi**

- `ChatbotApi`
- `ChatbotApiIntegration`
- `ChatbotApiRoutePost`
- `ChatbotApiStage`
- `ApiGatewayLambdaPermission`

**AgentInvokerFunction**

- `AgentInvokerLambdaRole`
- `AgentInvokerFunction`

**BucketCleanup**

- `BucketCleanup`

**BucketCleanupFunction**

- `BucketCleanupRole`
- `BucketCleanupFunction`

**KnowledgeBaseRole**

- `KnowledgeBaseRole`

**SchoolDocumentsBucket**

- `SchoolDocumentsBucket`

## 4. Data Models

El diagrama no define entidades de aplicación, esquemas de mensajes ni estructuras de datos. Documenta únicamente la topología de recursos AWS y sus relaciones.

### Topología de recursos

```mermaid
flowchart LR
  subgraph leftCol [Columna izquierda]
    SchoolGuideAgent
    ChatbotApi
    BucketCleanup
    KnowledgeBaseRole
  end

  subgraph midCol [Columna central]
    AgentInvokerFunction
    BucketCleanupFunction
  end

  subgraph rightCol [Columna derecha]
    SchoolDocumentsBucket
  end

  ChatbotApi --> AgentInvokerFunction
  BucketCleanup --> BucketCleanupFunction
  BucketCleanupFunction --> SchoolDocumentsBucket
  KnowledgeBaseRole --> SchoolDocumentsBucket
```

### Relaciones recurso a recurso

| Origen | Destino | Tipo de relación (según diagrama) |
|--------|---------|-------------------------------------|
| `ChatbotApi` | `AgentInvokerFunction` | Invocación API Gateway → Lambda |
| `BucketCleanup` | `BucketCleanupFunction` | Disparo de trigger → Lambda |
| `BucketCleanupFunction` | `SchoolDocumentsBucket` | Interacción Lambda → S3 |
| `KnowledgeBaseRole` | `SchoolDocumentsBucket` | Asociación IAM → S3 |

`SchoolGuideAgent` no tiene conexiones dibujadas con ningún otro bloque.

## 5. Error Handling

El diagrama no especifica manejo de errores a nivel aplicación (códigos HTTP, mensajes, reintentos ni políticas de fallback).

Límites estructurales visibles:

- `ApiGatewayLambdaPermission` habilita la invocación de `AgentInvokerFunction` desde `ChatbotApi`; su ausencia impediría la integración API → Lambda.
- No hay conexión dibujada entre `SchoolGuideAgent` y `AgentInvokerFunction`; el diagrama no define cómo ni si el agente participa en el flujo de la API.

Los escenarios de error funcionales se definirán cuando existan criterios EARS en `requirements.md`.

## 6. Testing

Validación de conectividad y arquitectura alineada con los flujos dibujados:

- [ ] Integración: `ChatbotApi` (ruta `ChatbotApiRoutePost`) invoca `AgentInvokerFunction`
- [ ] Integración: `BucketCleanup` dispara `BucketCleanupFunction`
- [ ] Integración: `BucketCleanupFunction` interactúa con `SchoolDocumentsBucket`
- [ ] Permisos: `KnowledgeBaseRole` puede acceder a `SchoolDocumentsBucket`
- [ ] Verificación: `SchoolGuideAgent` existe con `BedrockIamRole` (componente aislado en el diagrama)

Los tests funcionales y criterios EARS se completarán cuando exista `requirements.md`.
