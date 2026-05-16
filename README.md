# SCOPE

Specification Conflict & Oversight Prevention Engine
AI-assisted analysis for construction drawings, specifications, RFIs, and submittals
Detects contradictions, omissions, and coordination failures before they become field issues.

Context

Commercial construction projects generate enormous quantities of fragmented documentation:

* architectural drawings
* engineering sheets
* specifications
* RFIs
* submittals
* revision bulletins
* finish schedules
* code references

These documents are frequently inconsistent.

A single contradiction between:

* a detail drawing,
* a specification section,
* and a vendor submittal

can result in:

* failed inspections
* expensive rework
* schedule delays
* rejected materials
* change orders
* liability disputes

A significant number of conflicts must still be identified and resolved manually. The intention of SCOPE is to reduce that burden.

SCOPE ingests construction documents and performs:

* semantic conflict detection
* specification cross-referencing
* revision comparison
* duplicate RFI detection
* material inconsistency checks
* schedule/spec synchronization
* confidence-ranked issue reporting

The system combines:

* deterministic validation rules
* OCR and document parsing
* vector retrieval
* LLM-assisted reasoning
* citation-based evidence tracing

Every finding is linked directly back to source documents.

Example

Input

* Finish schedule specifies:
    “Tempered laminated glazing required at all stair enclosures.”
* Vendor submittal specifies:
    “1/4” tempered glazing.”
* Detail drawing references:
    “Safety glazing per code.”

Output

{
  "issue_type": "material_conflict",
  "severity": "high",
  "confidence": 0.93,
  "summary": "Submittal omits laminated glazing requirement for stair enclosure assembly.",
  "sources": [
    "A601 Detail 4",
    "08 88 13 Glazing Specification",
    "Vendor Submittal Package 12"
  ]
}

System Architecture

                ┌────────────────────┐
                │ PDF / Image Input  │
                └─────────┬──────────┘
                          │
               OCR + Layout Extraction
                          │
        ┌─────────────────┴─────────────────┐
        │                                   │
Document Chunking                 Metadata Extraction
        │                                   │
        └─────────────────┬─────────────────┘
                          │
                  Vector Embedding
                          │
                 Semantic Retrieval
                          │
        ┌─────────────────┴─────────────────┐
        │                                   │
  Rule Validation                  LLM Reasoning
        │                                   │
        └─────────────────┬─────────────────┘
                          │
                  Conflict Generation
                          │
                  Evidence Attribution
                          │
                    Review Dashboard

Technical Highlights

Retrieval-Augmented Validation

SCOPE does not rely on a single prompt against an entire document set.

Relevant sections are:

1. extracted
2. chunked
3. embedded
4. semantically retrieved
5. validated against domain-specific rules

This reduces hallucination risk and improves traceability.

Citation-Based Findings

Every issue includes:

* originating documents
* sheet references
* source excerpts
* confidence scores

The system is designed for reviewability, not autonomous decision-making.

Hybrid AI + Deterministic Rules

Certain checks are handled through explicit validation logic:

* door hardware consistency
* glazing type mismatches
* fire-rating conflicts
* finish schedule discrepancies

Others use semantic analysis:

* duplicate RFIs
* ambiguous coordination language
* implied conflicts across disciplines

Stack

Backend

* Java 21
* Spring Boot
* PostgreSQL
* pgvector
* Redis

AI / Parsing

* Apache PDFBox
* Tesseract OCR
* OpenAI embeddings
* retrieval pipeline
* rule evaluation engine

Frontend

* React
* TypeScript
* Tailwind
* PDF.js

Dashboard

The review interface is designed around real project workflows.

Features include:

* side-by-side source comparison
* confidence-ranked findings
* issue filtering by discipline
* source highlighting
* revision tracking
* audit logging

⸻

Performance

Current benchmark dataset:

* 1,240 document pages
* 317 known coordination issues
* 86% retrieval accuracy on labeled test cases

Average ingestion time:

* ~4.2 seconds per drawing sheet
* ~1.1 seconds per specification section

Design Goals

SCOPE is intentionally:

* review-oriented
* traceable
* deterministic where possible
* conservative in confidence scoring

The objective is not autonomous design review.

The objective is reducing document coordination failures at scale.

⸻

Future Work

* drawing geometry analysis
* symbol and callout recognition
* schedule extraction
* revision diff visualization
* local/offline inference support
* AutoCAD and Revit ingestion
* subcontractor-specific rule packs

Repository Structure

/backend
/frontend
/ingestion
/rules
/evaluation
/sample-projects
/docs

Running Locally

docker compose up

Then open:

http://localhost:3000

Disclaimer

SCOPE is a research and workflow-assistance tool.

Construction documents must always be reviewed by qualified professionals.