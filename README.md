# AI Regulatory Analyst

An AI application that compares regulatory documents, identifies changes, maps impacts to business processes and systems, and generates implementation artifacts for financial institutions.

## Overview

AI Regulatory Analyst helps transform regulatory text into an actionable change-management package.

Instead of only summarizing a regulation, the system identifies obligations, compares versions, classifies impacts, and produces traceable outputs such as requirements, user stories, controls, test cases, and stakeholder questions.

## Business Problem

Regulatory-change programs often require teams to:

- Interpret complex legal and regulatory text
- Compare new rules with existing requirements
- Identify impacted products and legal entities
- Map obligations to data, systems, and processes
- Create requirements and implementation plans
- Maintain traceability from source text to delivery artifacts

This work is manual, repetitive, and difficult to scale.

## Key Features

- Regulatory-document ingestion
- Clause and obligation extraction
- Version comparison
- Effective-date detection
- Applicability classification
- Impact assessment
- Requirement generation
- User-story and acceptance-criteria generation
- Control and test-case generation
- Traceability matrix
- Human review and approval
- Export to CSV, JSON, and Jira-compatible formats

## Example Use Case

Input:

- Prior regulatory version
- New regulatory version
- Existing policy
- System inventory
- Data dictionary

Output:

- Change summary
- New and modified obligations
- Impacted processes
- Impacted systems
- Required data elements
- Risks and controls
- Delivery backlog
- Test scenarios
- Open questions
- Source citations

## Architecture

```text
Regulatory Sources
       |
Ingestion and Segmentation
       |
Obligation Extraction
       |
Version Comparison
       |
Impact-Mapping Engine
       |
Artifact Generation
       |
Human Review and Approval
       |
Traceability Repository
```

## Suggested Technology Stack

- Python
- FastAPI
- OpenAI API
- PostgreSQL
- pgvector
- Pydantic
- Pandas
- Streamlit
- Docker
- Jira API integration
- GitHub Actions

## Repository Structure

```text
ai-regulatory-analyst/
├── app/
│   ├── ingestion/
│   ├── obligations/
│   ├── comparison/
│   ├── impact_mapping/
│   ├── artifact_generation/
│   ├── traceability/
│   └── api/
├── schemas/
├── templates/
├── data/
├── tests/
├── .env.example
└── README.md
```

## Example Obligation Schema

```json
{
  "obligation_id": "REG-001",
  "source_document": "Sample Regulation",
  "section": "4.2",
  "obligation_text": "Institutions must...",
  "action_type": "report",
  "effective_date": "2027-01-01",
  "applicability": ["domestic banks"],
  "confidence": 0.92,
  "review_status": "pending"
}
```

## Example Traceability Record

```json
{
  "obligation_id": "REG-001",
  "business_requirement_id": "BR-114",
  "user_story_id": "US-308",
  "system": "Liquidity Reporting Platform",
  "data_element": "Counterparty Type",
  "test_case_id": "TC-902"
}
```

## Getting Started

```bash
git clone https://github.com/<your-username>/ai-regulatory-analyst.git
cd ai-regulatory-analyst

python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env
uvicorn app.main:app --reload
```

## Evaluation

The system should be evaluated for:

- Obligation-extraction precision and recall
- Change-detection accuracy
- Applicability accuracy
- Citation correctness
- Impact-mapping quality
- Structured-output validity
- Human-review acceptance rate
- False-positive rate
- False-negative rate

## Governance

All generated outputs should be treated as draft analysis.

Required controls include:

- Human approval
- Source citations
- Version control
- Prompt and model tracking
- Audit logs
- Role-based access
- Confidence thresholds
- Escalation of ambiguous obligations

## Roadmap

- [ ] Clause-level comparison
- [ ] Obligation taxonomy
- [ ] Jira export
- [ ] Traceability dashboard
- [ ] Control-generation module
- [ ] Test-case-generation module
- [ ] Human-review workflow
- [ ] Azure deployment

## Resume Value

This project demonstrates:

- Regulatory technology
- LLM document analysis
- Enterprise workflow automation
- Business analysis
- Traceability and governance
- Structured output generation
- Financial-services domain specialization

## Disclaimer

This application does not provide legal advice. All regulatory interpretations require review by qualified legal, compliance, and risk professionals.
