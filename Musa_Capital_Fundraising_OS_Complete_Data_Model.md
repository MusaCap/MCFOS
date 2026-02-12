# Musa Capital Fundraising OS

## Complete & Comprehensive Data Model

------------------------------------------------------------------------

# 1. System Architecture Overview

The system is built around 6 core domains:

1.  Prospect Intelligence (Organizations)
2.  People & Contact Intelligence
3.  LP Thesis & Document Extraction
4.  Fit Scoring Engine
5.  Messaging & Outreach
6.  Compliance, Audit & Learning Loop

------------------------------------------------------------------------

# 2. Core Entity Relationship Overview

Organization ├── Person │ ├── EmailAddress │ ├── Interaction │ └──
RelationshipEdge │ ├── LPProfile │ ├── SourceDocument │ └──
ExtractedClaim │ ├── FitScore │ └── CommitmentHistory

Draft ├── DraftVersion └── ClaimReference

Campaign └── CampaignStep

Interaction └── ReplyAnalysis

------------------------------------------------------------------------

# 3. Core Relational Schema (PostgreSQL)

------------------------------------------------------------------------

## 3.1 organizations

``` sql
CREATE TABLE organizations (
    id UUID PRIMARY KEY,
    name TEXT NOT NULL,
    legal_name TEXT,
    type TEXT CHECK (type IN (
        'SFO','MFO','Endowment','Foundation',
        'FundOfFunds','RIA','Corporate','Other'
    )),
    aum_min BIGINT,
    aum_max BIGINT,
    headquarters_city TEXT,
    headquarters_state TEXT,
    headquarters_country TEXT,
    website TEXT,
    domain TEXT,
    venture_allocation_pct NUMERIC,
    emerging_manager_focus BOOLEAN,
    impact_focus BOOLEAN,
    status TEXT DEFAULT 'active',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

------------------------------------------------------------------------

## 3.2 organization_vertical_preferences

``` sql
CREATE TABLE organization_vertical_preferences (
    id UUID PRIMARY KEY,
    organization_id UUID REFERENCES organizations(id),
    vertical TEXT,
    confidence_score NUMERIC,
    source_document_id UUID,
    created_at TIMESTAMP DEFAULT NOW()
);
```

------------------------------------------------------------------------

## 3.3 people

``` sql
CREATE TABLE people (
    id UUID PRIMARY KEY,
    organization_id UUID REFERENCES organizations(id),
    first_name TEXT,
    last_name TEXT,
    full_name TEXT,
    title TEXT,
    seniority_level TEXT,
    decision_role_score NUMERIC,
    linkedin_url TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

------------------------------------------------------------------------

## 3.4 email_addresses

``` sql
CREATE TABLE email_addresses (
    id UUID PRIMARY KEY,
    person_id UUID REFERENCES people(id),
    email TEXT UNIQUE,
    source_type TEXT CHECK (source_type IN (
        'first_party','website','licensed_provider','pattern_inference'
    )),
    confidence_score NUMERIC,
    verification_status TEXT CHECK (verification_status IN (
        'verified','risky','invalid','unknown'
    )),
    is_primary BOOLEAN DEFAULT FALSE,
    last_verified_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW()
);
```

------------------------------------------------------------------------

## 3.5 source_documents

``` sql
CREATE TABLE source_documents (
    id UUID PRIMARY KEY,
    organization_id UUID REFERENCES organizations(id),
    source_type TEXT CHECK (source_type IN (
        'website','pdf','annual_report','news','crm_note'
    )),
    url TEXT,
    title TEXT,
    raw_text TEXT,
    embedding VECTOR(1536),
    created_at TIMESTAMP DEFAULT NOW()
);
```

------------------------------------------------------------------------

## 3.6 extracted_claims

``` sql
CREATE TABLE extracted_claims (
    id UUID PRIMARY KEY,
    organization_id UUID REFERENCES organizations(id),
    source_document_id UUID REFERENCES source_documents(id),
    claim_type TEXT,
    claim_text TEXT,
    confidence_score NUMERIC,
    used_in_personalization BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT NOW()
);
```

------------------------------------------------------------------------

## 3.7 lp_profiles

``` sql
CREATE TABLE lp_profiles (
    id UUID PRIMARY KEY,
    organization_id UUID UNIQUE REFERENCES organizations(id),
    venture_appetite TEXT,
    check_size_min BIGINT,
    check_size_max BIGINT,
    allocation_strategy TEXT,
    emerging_manager_language TEXT,
    impact_summary TEXT,
    thesis_summary TEXT,
    last_updated TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW()
);
```

------------------------------------------------------------------------

## 3.8 fit_scores

``` sql
CREATE TABLE fit_scores (
    id UUID PRIMARY KEY,
    organization_id UUID REFERENCES organizations(id),
    eligibility_score NUMERIC,
    alignment_score NUMERIC,
    structural_score NUMERIC,
    timing_score NUMERIC,
    relationship_score NUMERIC,
    total_score NUMERIC,
    explanation JSONB,
    scored_at TIMESTAMP DEFAULT NOW()
);
```

------------------------------------------------------------------------

## 3.9 relationship_edges

``` sql
CREATE TABLE relationship_edges (
    id UUID PRIMARY KEY,
    from_person_id UUID REFERENCES people(id),
    to_person_id UUID REFERENCES people(id),
    relationship_type TEXT,
    strength_score NUMERIC,
    source TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);
```

------------------------------------------------------------------------

## 3.10 campaigns

``` sql
CREATE TABLE campaigns (
    id UUID PRIMARY KEY,
    name TEXT,
    description TEXT,
    compliance_mode TEXT CHECK (compliance_mode IN ('506b','506c')),
    created_at TIMESTAMP DEFAULT NOW()
);
```

------------------------------------------------------------------------

## 3.11 campaign_steps

``` sql
CREATE TABLE campaign_steps (
    id UUID PRIMARY KEY,
    campaign_id UUID REFERENCES campaigns(id),
    step_order INT,
    delay_days INT,
    template_type TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);
```

------------------------------------------------------------------------

## 3.12 drafts

``` sql
CREATE TABLE drafts (
    id UUID PRIMARY KEY,
    organization_id UUID REFERENCES organizations(id),
    person_id UUID REFERENCES people(id),
    strategy_summary TEXT,
    compliance_mode TEXT,
    status TEXT CHECK (status IN (
        'generated','edited','approved','sent','archived'
    )),
    created_at TIMESTAMP DEFAULT NOW()
);
```

------------------------------------------------------------------------

## 3.13 draft_versions

``` sql
CREATE TABLE draft_versions (
    id UUID PRIMARY KEY,
    draft_id UUID REFERENCES drafts(id),
    content TEXT,
    edited_by TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);
```

------------------------------------------------------------------------

## 3.14 draft_claim_references

``` sql
CREATE TABLE draft_claim_references (
    id UUID PRIMARY KEY,
    draft_id UUID REFERENCES drafts(id),
    extracted_claim_id UUID REFERENCES extracted_claims(id),
    created_at TIMESTAMP DEFAULT NOW()
);
```

------------------------------------------------------------------------

## 3.15 interactions

``` sql
CREATE TABLE interactions (
    id UUID PRIMARY KEY,
    person_id UUID REFERENCES people(id),
    draft_id UUID REFERENCES drafts(id),
    email_address TEXT,
    subject TEXT,
    sent_at TIMESTAMP,
    opened_at TIMESTAMP,
    replied_at TIMESTAMP,
    reply_sentiment TEXT,
    meeting_scheduled BOOLEAN DEFAULT FALSE,
    outcome TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);
```

------------------------------------------------------------------------

## 3.16 suppression_list

``` sql
CREATE TABLE suppression_list (
    id UUID PRIMARY KEY,
    email TEXT UNIQUE,
    reason TEXT,
    added_at TIMESTAMP DEFAULT NOW()
);
```

------------------------------------------------------------------------

# 4. AI JSON Schemas

## LP Profile Schema

``` json
{
  "venture_appetite": "High | Medium | Low",
  "check_size_range": { "min": 250000, "max": 5000000 },
  "emerging_manager_focus": true,
  "vertical_preferences": ["Fintech","Healthtech"],
  "impact_orientation": true,
  "timing_signals": ["New CIO hired 2026"],
  "summary": "Invests in early-stage venture with focus on diverse managers."
}
```

------------------------------------------------------------------------

## Fit Score Schema

``` json
{
  "total_score": 84,
  "components": {
    "eligibility": 20,
    "alignment": 30,
    "structural": 14,
    "timing": 10,
    "relationship": 10
  },
  "justification": [
    "Has DEI mandate aligned with Musa",
    "Recent VC commitments",
    "Emerging manager language present"
  ]
}
```

------------------------------------------------------------------------

# 5. Indexing Strategy

``` sql
CREATE INDEX idx_org_type ON organizations(type);
CREATE INDEX idx_fit_score ON fit_scores(total_score DESC);
CREATE INDEX idx_email_verified ON email_addresses(verification_status);
CREATE INDEX idx_person_org ON people(organization_id);
CREATE INDEX idx_interaction_person ON interactions(person_id);
CREATE INDEX idx_lp_profile_org ON lp_profiles(organization_id);
```

Vector Index:

``` sql
CREATE INDEX idx_source_embedding
ON source_documents
USING ivfflat (embedding vector_cosine_ops);
```

------------------------------------------------------------------------

# 6. Compliance & Audit

``` sql
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY,
    entity_type TEXT,
    entity_id UUID,
    action TEXT,
    performed_by TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);
```

------------------------------------------------------------------------

# 7. Analytics Layer

``` sql
CREATE TABLE fundraising_metrics (
    id UUID PRIMARY KEY,
    date DATE,
    emails_sent INT,
    replies INT,
    meetings INT,
    positive_replies INT,
    bounce_rate NUMERIC,
    created_at TIMESTAMP DEFAULT NOW()
);
```

------------------------------------------------------------------------

# 8. Scalability Extensions

-   Multi-fund support (add fund_id)
-   Investor portal access control
-   Commitment tracking module
-   Capital call history
-   Fund II intelligence layer

------------------------------------------------------------------------

# 9. Summary

This data model:

-   Separates raw data from extracted intelligence
-   Enables explainable AI scoring
-   Preserves compliance auditability
-   Supports vector search (RAG)
-   Scales across multiple funds
-   Supports longitudinal fundraising learning
