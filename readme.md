# AlignKG: scholarly and practitioner knowledge graph construction

This repository holds the research code and the marketing ontology used for AlignKG. The paper builds TheoryKG from scholarly marketing abstracts and PracticeKG from practitioner articles under one ontology and one inventory of 41 relations, then aligns, merges, and screens cross-source candidates.

The public samples in `data/` are not the graphs reported in the paper. TheoryKG has 3,692 triples and PracticeKG has 19,355 triples. The judged AlignKG set has 20,729 triples. Those full graphs, the sampling logs, the correspondence partitions, and the Filter outputs are not in this repository.

## What is included

- `Step_1_Paper_Extraction/`: Crossref metadata retrieval and citation-graph code. `output/top_marketing_journals_papers.json` has 400 records, 100 from each of four marketing journals. 318 of those records have a usable abstract.
- `Step_2_Entity_Extraction/`: ontology-guided entity extraction and `semantic_filtered_marketing_ontology.json`.
- `Step_3_Triple_Extraction/`: candidate triple generation.
- `step_4_relation-canonicalization/`: mapping of extracted predicates onto the relation inventory.
- `step_5_graph-integration/`: alignment and completion experiments.
- `step_6_Downstream-utility/`: a separate downstream experiment script. The ICSC paper does not report that downstream probe.
- `data/theorykg_sample_100.csv` and `data/practicekg_sample_100.csv`: 100-row samples from local verification files. They are not TheoryKG or PracticeKG.

## Setup

```bash
export HF_TOKEN=""
pip install -r requirements.txt
```

Many scripts still use local dataset paths and GPU device indexes. Update those paths before running. The Harvard Business Review article text is not included.

## Pipeline order

```bash
python Step_1_Paper_Extraction/code/papers_top_journal.py
python Step_1_Paper_Extraction/code/citation_graph.py
python Step_2_Entity_Extraction/extract_entities_hbr.py
python Step_2_Entity_Extraction/extract_entities_llama3_abstracts.py
python Step_3_Triple_Extraction/sac_style_triples.py
python step_4_relation-canonicalization/main_hbr_rel_canon.py
python step_5_graph-integration/kg_completion_2.py
python step_5_graph-integration/kg_completion_amef.py
```

`step_5_graph-integration/alignkg_integration_experiment.py` is the integration experiment script. Its defaults are not a log of the validation scores reported in the paper.

## Requirements

Python 3.8 or later, with pandas, numpy, requests, tqdm, networkx, transformers, torch, sentence-transformers, scikit-learn, and pykeen. See `requirements.txt`.
