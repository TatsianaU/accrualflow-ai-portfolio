# Architecture

AccrualFlow AI is a web application with a React frontend, an Express backend and two databases. It currently runs locally for a single user.

## Components

```mermaid
flowchart LR
    user(["Accountant"]) --> ui

    subgraph FE["Frontend"]
        ui["React application"]
    end

    subgraph BE["Backend: Express API"]
        ingest["Ingestion<br/>file checks, duplicates"]
        extract["Extraction<br/>provider interface"]
        validate["Normalisation<br/>and validation"]
        engine["Accounting engine<br/>deterministic rules"]
        review["Review<br/>corrections, approval"]
        export["Excel export<br/>duplicate protection"]
    end

    subgraph AI["AI providers"]
        mock["Mock provider<br/>default"]
        openai["OpenAI<br/>optional"]
    end

    subgraph DB["Databases"]
        mongo[("MongoDB + GridFS<br/>original PDFs,<br/>raw AI responses")]
        pg[("PostgreSQL<br/>invoices, calculations,<br/>entries, audit log")]
    end

    ui -->|"REST / JSON"| ingest
    ui --> review
    ui --> export
    ingest --> mongo
    ingest --> extract
    extract --> mock
    extract -.-> openai
    extract --> mongo
    extract --> validate
    validate --> pg
    pg <--> engine
    pg <--> review
    pg <--> export
```

Image version: [architecture.png](../diagrams/architecture.png)

| Component | Responsibility |
| --- | --- |
| Frontend | Upload, review, correction, approval and export. It never contacts a database or AI provider directly |
| Ingestion | Checks the file type and size, detects duplicates and stores the original PDF |
| Extraction | Sends the PDF to the configured AI provider and stores the unchanged response |
| Normalisation and validation | Converts values to a uniform format and checks structure, totals and dates |
| Accounting engine | Calculates allocation and journal entries from stored data. Makes no AI calls |
| Review | Versions corrections, checks approvals and controls posting periods |
| Export | Creates the Excel workbook and prevents unintended duplicate exports |

## Processing flow

```mermaid
flowchart TD
    A["PDF Upload"] --> B["AI Extraction"]
    B --> C["Structured Data"]
    C --> D["Validation"]
    D --> E["Human Review"]
    E --> F["Accounting Engine"]
    F --> G["Journal Entry Proposals"]
    G --> H["Approval"]
    H --> I["Excel Export"]

    E -. "correct data, new version" .-> C
    G -. "open issue" .-> E

    classDef ai fill:#ede9fe,stroke:#7c3aed,color:#1f2937
    classDef rules fill:#dbeafe,stroke:#2563eb,color:#1f2937
    classDef human fill:#dcfce7,stroke:#16a34a,color:#1f2937
    class B ai
    class C,D,F,G rules
    class E,H human
```

Image version: [workflow.png](../diagrams/workflow.png)

## Design decisions

| Decision | Reason |
| --- | --- |
| AI behind a provider interface | The provider can be replaced, and the application can be tested without AI calls |
| Structured output with a fixed schema | Responses can be checked automatically. Invalid responses are rejected |
| Store first, then calculate | Calculations can be repeated without another AI call |
| Two databases | Original documents and raw responses stay separate from accounting data |
| Decimal arithmetic | Avoids rounding errors from floating-point numbers |
| Stored accounts and method per calculation | Later changes to settings do not alter existing results |
| Export history protected in the database | Exported entries cannot be changed or deleted unnoticed |

## Current limits

There is no user management, no cloud deployment, no monitoring and no ERP interface.
