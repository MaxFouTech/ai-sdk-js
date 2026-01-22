# Integrating Cohere Reranker with SAP AI Core SDK

## Overview

This document explains how to access the **Cohere Reranker model** (`cohere-reranker v3.5`) through the SAP AI Core SDK, despite the lack of native SDK support for this endpoint.

## What We Want to Do

Through SAP BTP AI Core Service, we have access to the Cohere Reranker model:

| Provider | Model | Version |
|----------|-------|---------|
| aicore-cohere (SAP-managed) | cohere-reranker | 3.5 (latest) |

The reranker model accepts a **query** and a list of **documents**, then returns those documents **ranked by relevance** to the query. This is extremely useful for:

- **RAG (Retrieval-Augmented Generation)** pipelines: improving retrieval quality by reranking initial search results
- **Search applications**: refining keyword/vector search results with semantic relevance
- **Document filtering**: selecting the most relevant documents before passing to an LLM

### API Endpoint

```
POST /inference/deployments/{deployment-id}/rerank
```

### Request Format

```json
{
  "model": "rerank-v3.5",
  "query": "What is the capital of the United States?",
  "documents": [
    "Carson City is the capital city of the American state of Nevada.",
    "The Commonwealth of the Northern Mariana Islands is a group of islands in the Pacific Ocean. Its capital is Saipan.",
    "Washington, D.C. is the capital of the United States. It is a federal district.",
    "Capital punishment has existed in the United States since before the United States was a country."
  ],
  "top_n": 3
}
```

### Response Format

```json
{
  "id": "22d1eb35-7635-4984-89ff-8cfdd240a0b4",
  "meta": {
    "api_version": {
      "version": "1"
    },
    "billed_units": {
      "search_units": 1
    }
  },
  "results": [
    {
      "index": 2,
      "relevance_score": 0.8742601
    },
    {
      "index": 0,
      "relevance_score": 0.17275754
    },
    {
      "index": 3,
      "relevance_score": 0.10782225
    }
  ]
}
```

The `results` array contains documents sorted by `relevance_score` (descending), with `index` referring to the original position in the input `documents` array.

---

## Why It's Not Supported in the Current SDK

### 1. No Rerank Endpoint in the SDK

The `@sap-ai-sdk/foundation-models` package only supports these endpoints:

| Endpoint | Client Class | Supported |
|----------|--------------|-----------|
| `/chat/completions` | `AzureOpenAiChatClient` | ✅ |
| `/embeddings` | `AzureOpenAiEmbeddingClient` | ✅ |
| `/completions` | (legacy) | ✅ |
| `/rerank` | - | ❌ |

The rerank endpoint simply doesn't exist in the SDK's OpenAPI specification (`packages/foundation-models/src/azure-openai/spec/inference.json`).

### 2. Cohere Is Not Part of AI Core Orchestration

The AI Core Orchestration service (`@sap-ai-sdk/orchestration`) provides a unified interface for various AI capabilities, but **Cohere reranker is not included** in the orchestration layer. It's only accessible as a direct inference deployment.

### 3. No Cohere-Specific Client

The SDK currently only has clients for:
- Azure OpenAI models
- AWS Bedrock models
- GCP Vertex AI models

There is no `CohereClient` or similar class for Cohere-specific endpoints.

---

## How to Monkey Patch the SDK

The good news is that the SDK exports the core HTTP utilities needed to make direct API calls. We can create our own `CohereRerankClient` that follows the same patterns as the existing SDK clients.

### Solution: Custom Cohere Rerank Client

The SDK's `executeRequest` function from `@sap-ai-sdk/core` handles:
- Authentication with AI Core
- Destination resolution
- Request/response handling

We can use this function directly to call the rerank endpoint.

### Implementation

Create a new file (e.g., `cohere-rerank-client.ts`):

```typescript
import { executeRequest } from '@sap-ai-sdk/core';
import type { HttpResponse } from '@sap-cloud-sdk/http-client';

// ============================================================================
// Type Definitions
// ============================================================================

/**
 * Request parameters for the Cohere Rerank API.
 */
export interface CohereRerankRequest {
  /**
   * The search query to compare documents against.
   */
  query: string;

  /**
   * List of documents to rerank. Can be strings or objects with a 'text' field.
   */
  documents: string[] | Array<{ text: string }>;

  /**
   * The model to use for reranking.
   * @default 'rerank-v3.5'
   */
  model?: string;

  /**
   * Number of top results to return.
   * If not specified, returns all documents.
   */
  top_n?: number;

  /**
   * Whether to return the document text in the response.
   * @default false
   */
  return_documents?: boolean;

  /**
   * Maximum number of chunks per document for long documents.
   */
  max_chunks_per_doc?: number;
}

/**
 * A single reranked result.
 */
export interface CohereRerankResult {
  /**
   * The index of this document in the original input array.
   */
  index: number;

  /**
   * The relevance score (0 to 1, higher is more relevant).
   */
  relevance_score: number;

  /**
   * The document text (only present if return_documents was true).
   */
  document?: { text: string };
}

/**
 * Response from the Cohere Rerank API.
 */
export interface CohereRerankResponseData {
  /**
   * Unique identifier for this rerank request.
   */
  id: string;

  /**
   * Reranked results sorted by relevance_score descending.
   */
  results: CohereRerankResult[];

  /**
   * Metadata about the request.
   */
  meta: {
    api_version: {
      version: string;
    };
    billed_units: {
      search_units: number;
    };
  };
}

// ============================================================================
// Response Wrapper Class
// ============================================================================

/**
 * Wrapper for Cohere Rerank API responses with convenience methods.
 */
export class CohereRerankResponse {
  /**
   * The parsed response data.
   */
  public readonly data: CohereRerankResponseData;

  constructor(public readonly rawResponse: HttpResponse) {
    this.data = rawResponse.data;
  }

  /**
   * Get the top-ranked result.
   */
  getTopResult(): CohereRerankResult | undefined {
    return this.data.results[0];
  }

  /**
   * Get all reranked results.
   */
  getResults(): CohereRerankResult[] {
    return this.data.results;
  }

  /**
   * Get just the relevance scores in order.
   */
  getScores(): number[] {
    return this.data.results.map(r => r.relevance_score);
  }

  /**
   * Get the original indices in reranked order.
   * Useful for reordering your original documents array.
   */
  getRankedIndices(): number[] {
    return this.data.results.map(r => r.index);
  }

  /**
   * Get the number of search units billed for this request.
   */
  getBilledUnits(): number {
    return this.data.meta?.billed_units?.search_units ?? 0;
  }

  /**
   * Reorder an array based on the reranking results.
   * @param items - Array to reorder (should match the documents array length)
   * @returns New array with items in reranked order
   */
  reorderItems<T>(items: T[]): T[] {
    return this.data.results.map(r => items[r.index]);
  }
}

// ============================================================================
// Client Class
// ============================================================================

/**
 * Client for the Cohere Rerank API on SAP AI Core.
 *
 * @example
 * ```typescript
 * const client = new CohereRerankClient('your-deployment-id');
 *
 * const response = await client.run({
 *   query: 'What is machine learning?',
 *   documents: [
 *     'Machine learning is a subset of artificial intelligence...',
 *     'The weather today is sunny...',
 *     'Deep learning uses neural networks...'
 *   ],
 *   top_n: 2
 * });
 *
 * console.log('Top result index:', response.getTopResult()?.index);
 * console.log('Ranked indices:', response.getRankedIndices());
 * ```
 */
export class CohereRerankClient {
  /**
   * Creates a new Cohere Rerank client.
   *
   * @param deploymentId - The AI Core deployment ID for the Cohere reranker
   * @param resourceGroup - The AI Core resource group (default: 'default')
   */
  constructor(
    private deploymentId: string,
    private resourceGroup: string = 'default'
  ) {}

  /**
   * Rerank documents based on their relevance to a query.
   *
   * @param request - The rerank request parameters
   * @returns The rerank response with convenience methods
   */
  async run(request: CohereRerankRequest): Promise<CohereRerankResponse> {
    const response = await executeRequest(
      {
        url: `/inference/deployments/${this.deploymentId}/rerank`,
        resourceGroup: this.resourceGroup
      },
      {
        model: 'rerank-v3.5',
        ...request
      }
    );

    return new CohereRerankResponse(response);
  }
}
```

### Usage Examples

#### Basic Usage

```typescript
import { CohereRerankClient } from './cohere-rerank-client';

// Create client with your deployment ID
const reranker = new CohereRerankClient('d1234567-abcd-1234-efgh-567890abcdef');

// Rerank documents
const response = await reranker.run({
  query: 'What is the capital of the United States?',
  documents: [
    'Carson City is the capital city of the American state of Nevada.',
    'The Commonwealth of the Northern Mariana Islands is a group of islands in the Pacific Ocean.',
    'Washington, D.C. is the capital of the United States. It is a federal district.',
    'Capital punishment has existed in the United States since before the United States was a country.'
  ],
  top_n: 3
});

// Get results
console.log('Top result:', response.getTopResult());
// { index: 2, relevance_score: 0.8742601 }

console.log('All scores:', response.getScores());
// [0.8742601, 0.17275754, 0.10782225]

console.log('Ranked indices:', response.getRankedIndices());
// [2, 0, 3]
```

#### Integration with RAG Pipeline

```typescript
import { CohereRerankClient } from './cohere-rerank-client';

async function ragWithReranking(query: string, vectorSearchResults: Document[]) {
  const reranker = new CohereRerankClient('your-deployment-id');

  // Rerank the vector search results
  const response = await reranker.run({
    query,
    documents: vectorSearchResults.map(doc => doc.content),
    top_n: 5  // Keep only top 5 most relevant
  });

  // Reorder original documents based on reranking
  const rerankedDocs = response.reorderItems(vectorSearchResults);

  // Now pass rerankedDocs to your LLM for generation
  return rerankedDocs;
}
```

#### Finding Your Deployment ID

```typescript
import { DeploymentApi } from '@sap-ai-sdk/ai-api';

async function findCohereRerankDeployment(): Promise<string> {
  const { resources } = await DeploymentApi.deploymentQuery(
    {
      scenarioId: 'foundation-models',
      status: 'RUNNING'
    },
    { 'AI-Resource-Group': 'default' }
  ).execute();

  // Find the Cohere reranker deployment
  const cohereDeployment = resources.find(
    d => d.details?.resources?.backendDetails?.model?.name === 'cohere-reranker'
  );

  if (!cohereDeployment) {
    throw new Error('No running Cohere reranker deployment found');
  }

  console.log('Found deployment:', cohereDeployment.id);
  return cohereDeployment.id;
}
```

---

## Summary

| Aspect | Details |
|--------|---------|
| **Problem** | Cohere reranker is available in AI Core but not exposed in the SDK |
| **Root Cause** | No `/rerank` endpoint in SDK's OpenAPI spec; no Cohere-specific client |
| **Solution** | Use `executeRequest` from `@sap-ai-sdk/core` to call the endpoint directly |
| **Endpoint** | `POST /inference/deployments/{id}/rerank` |
| **Dependencies** | Only `@sap-ai-sdk/core` (already part of the SDK) |

This approach follows the same patterns used internally by the SDK, ensuring compatibility with AI Core authentication, destinations, and request handling.
