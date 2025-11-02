# CADEC ADR Extraction & Evaluation Pipeline
This project implements a comprehensive NLP pipeline for extracting and evaluating Adverse Drug Reactions (ADRs) and related medical entities from forum posts in the CADEC corpus. It spans entity enumeration, BIO tagging, model prediction, performance evaluation, and SNOMED CT code mapping.

## Tasks Overview
### Task 1: Entity Enumeration
- Parses all .ann files in the original/ directory.
- Enumerates distinct entities for each label type: ADR, Drug, Disease, Symptom.
- Outputs total unique entities per label.
### Task 2: Prompt Design for BIO Tagging
- Uses a Hugging Face LLM (e.g., d4data/biomedical-ner-all) to label forum posts.
- Step a: Predicts BIO/IOB tags for each word in a post.
- Step b: Converts BIO tags to span-based annotations matching CADEC format.
### Task 3: Entity-Level Performance
- Evaluates predicted entities against original CADEC annotations.
- Computes precision, recall, and F1 score for all entity types.
### Task 4: ADR-Specific Evaluation (MedDRA)
- Filters predictions to ADR entities.
- Compares against MedDRA annotations.
- Highlights false positives and false negatives at token level.
### Task 5: Batch Evaluation
- Randomly samples 50 forum posts.
- Evaluates model performance across the batch.
- Aggregates precision, recall, and F1 with standard deviation.
### Task 6: SNOMED CT Mapping
- Maps predicted ADR spans to SNOMED CT codes using:
- 6a: Fuzzy string matching (fuzz.token_sort_ratio)
- 6b: Semantic similarity via BioClinicalBERT embeddings
- Compares both methods and logs matched codes and descriptions.

## Model: MedicalNERLabeler
- Uses d4data/biomedical-ner-all for token classification.
- Converts BIO-tagged tokens to entity spans.
- Supports prediction and formatting for evaluation.

## Evaluation Functions
- enumerate_entities(): Entity enumeration
- demonstrate(): Prompt-based BIO tagging and conversion
- evaluate_task3(): Entity-level metrics
- evaluate_task4(): ADR-only metrics using MedDRA
- evaluate_task5(): Batch evaluation on 50 samples
- evaluate_task6(): SNOMED CT mapping via string and embedding similarity

## Dependencies
```bash
pip install transformers torch numpy scikit-learn fuzzywuzzy tqdm
```
