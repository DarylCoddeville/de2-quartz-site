---
title: Projet final — Preuves
publish: true
permalink: /Projet/proof
---
# Preuves et artefacts du pipeline

Cette page regroupe les preuves d'exécution citées dans le [rapport du projet](/Projet/DE2_Project_Report) : plans physiques Spark (`EXPLAIN FORMATTED`), data card du dataset LLM-ready, et progression du streaming.

## Data card (dataset LLM-ready)

```json
{
  "name": "HLTV CS:GO Match Descriptions",
  "source": "HLTV_CSGO",
  "version": "v1.0",
  "size_rows": 45771,
  "size_mb": 2.898,
  "schema": {
    "doc_id": "string",
    "text": ">= 100 chars",
    "content_hash": "xxhash64"
  },
  "quality_filters": [
    "min_text_length=100",
    "xxhash64 dedup",
    "null dropped"
  ],
  "intended_use": "LLM fine-tuning / RAG on CS:GO match history"
}
```

## Progression du streaming (`query.lastProgress`)

```json
{
  "id": "3b4c7990-006d-48df-bea6-7cfa8300aa18",
  "runId": "6177d5b0-06df-4ee0-b24c-6e3faa05f06b",
  "name": null,
  "timestamp": "2026-05-11T10:51:00.001Z",
  "batchId": 5,
  "batchDuration": 4,
  "durationMs": {
    "latestOffset": 3,
    "triggerExecution": 4
  },
  "eventTime": {
    "watermark": "2020-03-17T22:50:00.000Z"
  },
  "stateOperators": [
    {
      "operatorName": "stateStoreSave",
      "numRowsTotal": 3,
      "numRowsUpdated": 0,
      "numRowsRemoved": 0,
      "allUpdatesTimeMs": 74,
      "allRemovalsTimeMs": 22,
      "commitTimeMs": 900,
      "memoryUsedBytes": 4528,
      "numRowsDroppedByWatermark": 0,
      "numShufflePartitions": 8,
      "numStateStoreInstances": 8,
      "customMetrics": {
        "SnapshotLastUploaded.partition_2_default": -1,
        "SnapshotLastUploaded.partition_4_default": -1,
        "SnapshotLastUploaded.partition_5_default": -1,
        "SnapshotLastUploaded.partition_6_default": -1,
        "SnapshotLastUploaded.partition_7_default": -1,
        "loadedMapCacheHitCount": 64,
        "loadedMapCacheMissCount": 0,
        "stateOnCurrentVersionSizeBytes": 1704
      }
    }
  ],
  "sources": [
    {
      "description": "FileStreamSource[file:/home/daryl/Data_engineering/data/project/landing]",
      "startOffset": "{'logOffset': 4}",
      "endOffset": "{'logOffset': 4}",
      "latestOffset": "None",
      "numInputRows": 0,
      "inputRowsPerSecond": 0.0,
      "processedRowsPerSecond": 0.0,
      "metrics": {}
    }
  ],
  "sink": {
    "description": "FileSink[file:/home/daryl/Data_engineering/outputs/project/streaming]",
    "numOutputRows": -1,
    "metrics": {}
  },
  "numInputRows": 0,
  "inputRowsPerSecond": 0.0,
  "processedRowsPerSecond": 0.0,
  "observedMetrics": {}
}
```

## Plans physiques Spark (EXPLAIN FORMATTED)

- [Bronze → Silver](/Projet/proof/plan_silver.txt)
- [Silver → Gold (ETL)](/Projet/proof/plan_etl_silver_to_gold.txt)
- [Construction de l'index inversé](/Projet/proof/plan_index_build.txt)
- [Requête sur l'index](/Projet/proof/plan_query.txt)
- [Clustering KMeans](/Projet/proof/plan_clustering.txt)
- [Curation LLM](/Projet/proof/plan_llm_curation.txt)
- [Compaction — avant](/Projet/proof/plan_compaction_before.txt)
- [Compaction — après](/Projet/proof/plan_compaction_after.txt)
