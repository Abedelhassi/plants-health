# Unified Agricultural Knowledge Graph (EPPO + USDA + CABI)

A high-performance, logically consistent Agricultural Knowledge Graph integrating taxonomic hierarchies (**EPPO**), pathogen-host relations (**USDA**), and scientific literature grounding (**CABI**). The unified system exports seamlessly to **JSON**, **OWL 2 (Protégé / HermiT)**, and **SWI-Prolog**.

## Key Metrics & Datasets

| Metric | Value |
| :--- | :--- |
| **Total Unified Entities** | `124,395` |
| **Hierarchical Taxonomic Links (EPPO)** | `122,450` |
| **CABI-Enriched Document Links** | `21,906` (`2,617` entities enriched) |
| **EPPO Replaced Code Rules** | `2,770` |
| **Clean Scientific Pathogen-Host Relations (USDA)** | `9` (after removing `210` noisy/lab IDs) |
| **OWL Individuals (Protégé Ready)** | `20,935` |

## Problems Solved & Data Engineering

1. **EPPO Taxonomy Resolution:** Mapped legacy/deprecated codes to their active canonical codes via `eppo_replaced_codes.csv` and extracted `t_links` hierarchies.
2. **USDA Noise & Lab ID Filtering:** Implemented a `STOP_WORDS` filter (`high`, `low`, `severe`, etc.) and strict regex validation to remove non-scientific laboratory identifiers and descriptive noise from pathogen-host relations.
3. **Ontological Classification Refinement (`refine_owl_class`):** Fixed default class mapping so insects, vectors, and pests (e.g., *Aedes aegypti*) are accurately classified under `PathogenOrPest` instead of `Crop`.
4. **CABI Fast Grounding:** Indexed scientific bigrams across `title`, `description`, and `body` fields to link entities directly to real CABI document IDs and metadata.

## Automated Hallucination & Consistency Audit

| Audit Check | Result | Hallucination Rate |
| :--- | :--- | :--- |
| **Pathogen-Host Relations (USDA)** | `0 / 9` invalid | **0.00%** |
| **Insects Misclassified as `Crop`** | `0 / 124,395` | **0.0000%** |
| **CABI Grounding (Missing Doc ID)** | `0 / 21,906` | **0.00%** |
| **Residual Broken EPPO Hierarchy Links** | `564 / 122,450` | **0.4606%** |

- **Protégé (HermiT Reasoner):** Verified **logically consistent** (zero unsatisfiable/red classes).
- **SWI-Prolog:** Verified recursive taxonomic traversal (`is_descendant/2`) and CABI cross-querying (`cabi_docs_for_group/5`).

## System Architecture

```text
EPPO (SQLite + Replaced CSV) ─┐
USDA (Clean Entities + Rels) ─┼─► merge_final_all_in_one.py ─┬─► output/master_knowledge_graph.json
CABI (Scientific Documents)  ─┘   (Clean + Refine + Enrich)  ├─► output/master_agricultural_ontology.owl
                                                             └─► output/master_agricultural_kb.pl
Quick Start
1. Rebuild Unified Outputs
Bash
python merge_final_all_in_one.py
2. Query in SWI-Prolog
Prolog
?- consult(['output/master_agricultural_kb.pl']).
?- entity(ID, 'Aedes aegypti', Type, _).
ID = 'AEDSAE',
Type = 'PathogenOrPest'.
3. Reason in Protégé
Open output/master_agricultural_ontology.owl in Protégé and click Reasoner -> HermiT -> Start reasoner (Ctrl + R).

Authors
Abed-El-Hassib Lakhdari

Houdaifa Ati
