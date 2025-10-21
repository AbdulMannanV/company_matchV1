# Product Requirements Document (PRD)
## AI-Powered Company Matching & Deduplication System

**Version**: 2.0
**Date**: October 16, 2025
**Status**: MVP/Proof of Concept
**Owner**: [To be assigned]
**Stakeholders**: Operations Team, Data Team, Engineering Team

---

## 1. Executive Summary

### Problem Statement
We process millions of shipment records containing company names that are:
- Messy and inconsistent (typos, abbreviations, formatting variations)
- Potentially duplicates of the same entity with different spellings
- Difficult to distinguish from similarly-named but completely different companies
- Require matching against authoritative external data (Dun & Bradstreet) to obtain DUNS numbers

Currently, this matching is done **manually** by reviewing 3-5 DnB candidate companies per shipment record - a process that doesn't scale to millions of records.

### Solution
Build an AI-powered system that automates the company matching process by:
1. Cleaning and normalizing company names using LLMs
2. Fetching candidate companies from DnB scraper
3. Intelligently selecting the correct match using contextual AI reasoning
4. Assigning DUNS numbers as the source of truth for company identity
5. Building a cache to avoid redundant processing

### Success Criteria
- **80%+ matching accuracy** (validated against manual reviews)
- Process **thousands of records per month** initially
- **Scalable architecture** ready for millions of records
- **Cost-effective** through smart caching and model selection

---

## 2. Background & Context

### Why DUNS Numbers Matter
- **DUNS (Data Universal Numbering System)** is the unique identifier for companies globally
- Only DnB knows the authoritative DUNS mapping
- Two records with **same DUNS = same company** (ground truth)
- Two records with **different DUNS = different companies** (even if names look identical)

### Why Rules-Based Logic Fails
- "Apple Inc" (USA) and "Apple Operations International" (Ireland) → **Same DUNS** ✅
- "Global Trading Ltd" (USA) and "Global Trading Ltd" (China) → **Different DUNS** ❌
- "American Express" and "American Airlines" → **Different companies** despite name overlap ❌

**Conclusion**: Cannot be solved with if/else logic - requires semantic understanding via LLM.

### Current Manual Process
1. Receive shipment data with company name
2. Clean up the name manually
3. Query DnB scraper → returns 3-5 candidate companies
4. **Human reviews and selects** the correct match
5. DUNS number assigned

**Bottleneck**: Step 4 doesn't scale to millions of records.

---

## 3. User Stories & Acceptance Criteria

### Epic 1: Company Name Cleanup
**As a** data processor
**I want** messy company names automatically cleaned and normalized
**So that** DnB queries return better candidate matches

**Acceptance Criteria**:
- ✅ Handles common variations: "Corp" → "Corporation", "Ltd" → "Limited"
- ✅ Removes extraneous text: "Apple Inc - Logistics Dept" → "Apple Inc"
- ✅ Expands abbreviations contextually: "IBM" → "International Business Machines"
- ✅ Handles multiple languages and character sets (Latin, Chinese, Arabic)
- ✅ Returns confidence score for cleanup quality

**Story Points**: 5
**ETA**: 1 week

---

### Epic 2: DnB Integration & Candidate Retrieval
**As a** system operator
**I want** to automatically fetch candidate companies from DnB
**So that** the LLM has a curated list to choose from

**Acceptance Criteria**:
- ✅ Integrates with existing DnB scraper API (HTTP client)
- ✅ Sends cleaned company name + context (country, address, industry)
- ✅ Receives 3-1000 candidate companies with DUNS numbers
- ✅ Handles API errors gracefully (timeouts, rate limits, empty responses)
- ✅ Logs all API calls for debugging

**Story Points**: 3
**ETA**: 3-5 days

---

### Epic 3: Country-Based Filtering
**As a** business analyst
**I want** same-country companies filtered out
**So that** we only match cross-border partnerships

**Acceptance Criteria**:
- ✅ Compares shipment country vs candidate company country
- ✅ Handles country name variations (USA/United States, UK/United Kingdom)
- ✅ Configurable: option to disable filter if needed
- ✅ Logs filtered-out companies for audit

**Story Points**: 2
**ETA**: 2-3 days

---

### Epic 4: AI-Powered Matching Engine
**As a** system
**I want** to intelligently select the correct company from DnB candidates
**So that** the right DUNS number is assigned with high confidence

**Acceptance Criteria**:
- ✅ Uses GPT-4o for semantic matching
- ✅ Considers multiple signals: name similarity, industry, address, business type
- ✅ Processes candidates in batches (configurable chunk size)
- ✅ Returns top 3-5 matches with reasoning
- ✅ Handles edge cases: no matches, multiple equally valid matches
- ✅ Provides confidence score (0-100) for each match

**Story Points**: 8
**ETA**: 2 weeks

---

### Epic 5: Match Verification & Confidence Scoring
**As a** quality assurance analyst
**I want** top matches verified with confidence scores
**So that** I can trust the automated decisions or flag uncertain cases for review

**Acceptance Criteria**:
- ✅ Takes top 3-5 matches from matching engine
- ✅ Uses LLM to validate each match independently
- ✅ Returns final confidence score with detailed reasoning
- ✅ Categorizes results:
  - High confidence (80-100): Auto-accept
  - Medium confidence (60-79): Review recommended
  - Low confidence (40-59): Manual review required
  - No match (0-39): No valid candidate found

**Story Points**: 5
**ETA**: 1 week

---

### Epic 6: Caching & Deduplication
**As a** cost-conscious engineer
**I want** previously matched companies cached
**So that** we avoid redundant DnB calls and LLM processing

**Acceptance Criteria**:
- ✅ Stores successful matches in database (company name → DUNS mapping)
- ✅ Checks cache before calling DnB scraper
- ✅ Handles fuzzy lookups (minor spelling variations hit cache)
- ✅ Configurable cache TTL (time-to-live)
- ✅ Cache invalidation strategy for outdated data

**Story Points**: 5
**ETA**: 1 week

---

### Epic 7: Batch Processing & Pipeline Orchestration
**As a** system operator
**I want** to process thousands of shipment records in batch
**So that** I can run overnight jobs and track progress

**Acceptance Criteria**:
- ✅ Reads CSV/Excel input files with shipment data
- ✅ Processes records sequentially with progress tracking
- ✅ Resume capability (skip already processed records)
- ✅ Error handling: continue processing on individual failures
- ✅ Outputs results in JSON and CSV formats
- ✅ Generates summary report (match rate, confidence distribution, errors)

**Story Points**: 8
**ETA**: 2 weeks

---

### Epic 8: Monitoring, Logging & Observability
**As a** DevOps engineer
**I want** comprehensive logging and metrics
**So that** I can debug issues and track system performance

**Acceptance Criteria**:
- ✅ Logs all pipeline stages with timestamps
- ✅ Tracks API usage (OpenAI tokens, DnB calls, costs)
- ✅ Records errors with full context (shipment ID, stage, input data)
- ✅ Metrics: processing time, match rate, confidence distribution
- ✅ Configurable log levels (DEBUG, INFO, WARN, ERROR)

**Story Points**: 3
**ETA**: 3-5 days

---

## 4. System Architecture

### 4.1 High-Level Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│  INPUT: Shipment CSV (millions of records)                     │
│  Fields: company_name, country, address, industry, etc.        │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│  STAGE 1: Company Name Cleanup                                  │
│  - GPT-4o-mini extracts clean company name                      │
│  - Handles: typos, abbreviations, extraneous text               │
│  - Output: "Apple Inc" (from "Apple Inc. - Logistics Dept")    │
│  ETA: ~0.5s per record | Cost: ~$0.0001 per record              │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│  CACHE CHECK: Have we matched this company before?              │
│  - Fuzzy lookup in SQLite/PostgreSQL                            │
│  - If HIT → Return cached DUNS number (skip steps 2-5)          │
│  - If MISS → Continue to DnB lookup                             │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│  STAGE 2: DnB Candidate Retrieval                               │
│  - API call to DnB scraper with cleaned name + context          │
│  - Returns: 3-1000 companies with DUNS numbers                  │
│  - Handles: API errors, timeouts, rate limits                   │
│  ETA: ~2-5s per record | Cost: Handled externally               │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│  STAGE 3: Country Filtering                                     │
│  - Remove candidates from same country as shipment              │
│  - Business rule: Only cross-border matches                     │
│  - Handles: Country name normalization                          │
│  ETA: ~0.01s per record | Cost: $0                              │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│  STAGE 4: AI Matching Engine                                    │
│  - GPT-4o analyzes shipment vs. candidates                      │
│  - Considers: name, industry, address, business type            │
│  - Processes in chunks (100 companies/call for large sets)      │
│  - Returns: Top 3-5 matches with reasoning                      │
│  ETA: ~3-8s per record | Cost: ~$0.005-0.02 per record          │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│  STAGE 5: Verification & Confidence Scoring                     │
│  - GPT-4o validates each top match independently                │
│  - Assigns confidence score (0-100)                             │
│  - Provides reasoning for decision                              │
│  - Selects final best match or flags for review                 │
│  ETA: ~2-5s per record | Cost: ~$0.003-0.01 per record          │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│  CACHE UPDATE: Store successful match                           │
│  - Save: company_name → DUNS mapping                            │
│  - Enable future cache hits                                     │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│  OUTPUT: Match Results (JSON/CSV)                               │
│  - Original shipment data                                       │
│  - Matched company details (name, country, address, DUNS)       │
│  - Confidence score & reasoning                                 │
│  - Processing metadata (time, cost, model used)                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 Component Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        main.py (Orchestrator)                    │
│  - Reads input CSV                                               │
│  - Coordinates pipeline stages                                   │
│  - Handles batch processing & progress tracking                  │
│  - Writes output files                                           │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌──────────────────┬──────────────────┬─────────────────┬─────────┐
│  src/cleanup/    │  src/matching/   │ src/verification│ src/utils│
│  name_cleaner.py │  matcher.py      │ verifier.py     │ cache.py │
│                  │  chunker.py      │ scorer.py       │ api.py   │
│  - GPT cleanup   │  - Batch logic   │ - Confidence    │ - OpenAI │
│  - Prompt eng    │  - LLM matching  │ - Validation    │ - DnB    │
│                  │                  │                 │ - Config │
└──────────────────┴──────────────────┴─────────────────┴─────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│                  src/filters/country_filter.py                   │
│  - Country normalization                                         │
│  - Same-country removal                                          │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│                  Database (SQLite/PostgreSQL)                    │
│  - Cache: company_name → DUNS mappings                           │
│  - History: all processed shipments                              │
│  - Metrics: accuracy, processing times, costs                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## 5. Technical Specifications

### 5.1 Technology Stack

| Component | Technology | Justification |
|-----------|-----------|---------------|
| Language | Python 3.10+ | Rich AI/ML ecosystem, team expertise |
| LLM Provider | OpenAI (GPT-4o, GPT-4o-mini) | Best accuracy for semantic matching |
| Data Processing | pandas | Industry standard for CSV/tabular data |
| API Client | requests + retry logic | Reliable HTTP with exponential backoff |
| Caching | SQLite (MVP) → PostgreSQL (prod) | Simple for POC, scalable for production |
| Config Management | python-dotenv + Pydantic | Type-safe configuration |
| String Matching | rapidfuzz | Fallback for fuzzy deduplication |
| Testing | pytest + pytest-cov | Standard Python testing framework |
| Logging | Python logging module | Built-in, configurable, production-ready |

### 5.2 API Dependencies

**OpenAI API**:
- **Models**:
  - `gpt-4o-mini`: Name cleanup (cost-effective)
  - `gpt-4o`: Matching & verification (high accuracy)
- **Rate Limits**: 10,000 TPM (tokens per minute) - monitor usage
- **Error Handling**: Retry with exponential backoff (max 3 retries)

**DnB Scraper API**:
- **Endpoint**: [To be provided by team]
- **Authentication**: API key via header
- **Response Format**: JSON with company array + DUNS numbers
- **Timeout**: 30s per request
- **Rate Limits**: [To be confirmed]

### 5.3 Data Models (Pydantic)

```python
class ShipmentRecord(BaseModel):
    shipment_id: str
    company_name: str
    country: str
    address: Optional[str] = None
    industry: Optional[str] = None
    additional_context: Optional[Dict[str, Any]] = None

class DnBCandidate(BaseModel):
    duns_number: str
    company_name: str
    country: str
    address: Optional[str] = None
    industry: Optional[str] = None
    confidence_from_dnb: Optional[float] = None

class MatchResult(BaseModel):
    shipment_id: str
    original_company_name: str
    cleaned_company_name: str
    match_found: bool
    matched_company: Optional[DnBCandidate] = None
    confidence_score: float  # 0-100
    match_type: str  # "exact", "fuzzy", "verified", "no_match"
    reasoning: str
    timestamp: datetime
    processing_time_seconds: float
    cache_hit: bool
    cost_estimate: float  # USD
```

### 5.4 Configuration Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `OPENAI_MODEL_CLEANUP` | gpt-4o-mini | Model for name cleanup |
| `OPENAI_MODEL_MATCHING` | gpt-4o | Model for matching |
| `OPENAI_MODEL_VERIFICATION` | gpt-4o | Model for verification |
| `BATCH_SIZE` | 100 | Companies per LLM call |
| `CONFIDENCE_THRESHOLD` | 60 | Minimum score to accept match |
| `MAX_RETRIES` | 3 | API retry attempts |
| `CACHE_TTL_DAYS` | 90 | Cache expiration |
| `ENABLE_COUNTRY_FILTER` | true | Filter same-country matches |
| `LOG_LEVEL` | INFO | Logging verbosity |

---

## 6. Detailed Implementation Plan

### Phase 1: Foundation (Week 1-2)
**Epic**: Setup & Core Infrastructure
**Duration**: 1.5 weeks
**Team**: 1 Backend Engineer

**Tasks**:
1. **Project Setup**
   - Initialize Python project structure
   - Configure dependencies (requirements.txt)
   - Setup .env configuration
   - Create database schema (SQLite)
   - **ETA**: 1 day

2. **API Client Development**
   - OpenAI client with retry logic
   - DnB scraper client
   - Error handling & logging
   - **ETA**: 2 days

3. **Data Models**
   - Pydantic models for all data structures
   - Validation logic
   - **ETA**: 1 day

4. **Unit Test Framework**
   - Setup pytest
   - Mock API clients
   - Test data fixtures
   - **ETA**: 1 day

**Deliverable**: Working API clients, data models, test framework

---

### Phase 2: Core Pipeline (Week 3-5)
**Epic**: Implement 5-stage matching pipeline
**Duration**: 3 weeks
**Team**: 1 Backend Engineer + 1 AI/Prompt Engineer

**Tasks**:
1. **Company Name Cleanup Module**
   - Prompt engineering for GPT-4o-mini
   - Handle edge cases (multi-company strings, typos)
   - Unit tests with real examples
   - **ETA**: 1 week

2. **DnB Integration**
   - Implement scraper API calls
   - Handle response parsing
   - Error scenarios (empty results, timeouts)
   - **ETA**: 3 days

3. **Country Filtering**
   - Country name normalization
   - Filter logic with config toggle
   - **ETA**: 2 days

4. **AI Matching Engine**
   - Prompt engineering for GPT-4o
   - Chunking logic for large candidate sets
   - Top-N selection with reasoning
   - **ETA**: 1.5 weeks

5. **Verification Module**
   - Independent validation prompts
   - Confidence scoring algorithm
   - Reasoning extraction
   - **ETA**: 1 week

**Deliverable**: End-to-end pipeline processing single records

---

### Phase 3: Batch Processing & Optimization (Week 6-7)
**Epic**: Scale to thousands of records
**Duration**: 2 weeks
**Team**: 1 Backend Engineer

**Tasks**:
1. **Batch Orchestration**
   - CSV input parsing
   - Sequential processing with progress bar
   - Resume from checkpoint
   - **ETA**: 3 days

2. **Caching Layer**
   - Database schema for cache
   - Fuzzy lookup logic
   - Cache hit/miss tracking
   - **ETA**: 1 week

3. **Output Generation**
   - JSON formatter
   - CSV exporter
   - Summary report generator
   - **ETA**: 2 days

**Deliverable**: System processing 1000+ records with caching

---

### Phase 4: Testing & Validation (Week 8-9)
**Epic**: Validate accuracy & reliability
**Duration**: 2 weeks
**Team**: 1 QA Engineer + 1 Data Analyst

**Tasks**:
1. **Ground Truth Dataset**
   - Manually label 200-500 shipment records
   - Include diverse company types
   - Edge cases (generic names, non-English, etc.)
   - **ETA**: 1 week

2. **Accuracy Testing**
   - Run pipeline on ground truth dataset
   - Measure accuracy, precision, recall
   - Analyze failure patterns
   - **ETA**: 3 days

3. **Prompt Iteration**
   - Refine prompts based on failures
   - Re-test and measure improvement
   - **ETA**: 4 days

**Deliverable**: Validated 80%+ accuracy on test set

---

### Phase 5: Deployment & Monitoring (Week 10)
**Epic**: Production readiness
**Duration**: 1 week
**Team**: 1 DevOps Engineer + 1 Backend Engineer

**Tasks**:
1. **Logging & Monitoring**
   - Structured logging to files
   - Metrics collection (cost, time, accuracy)
   - Error alerting
   - **ETA**: 3 days

2. **Documentation**
   - API documentation
   - Runbook for operators
   - Configuration guide
   - **ETA**: 2 days

3. **Deployment**
   - Containerization (Docker)
   - Deploy to staging environment
   - Run pilot batch (1000 records)
   - **ETA**: 2 days

**Deliverable**: Production-ready system in staging

---

## 7. Timeline Summary

| Phase | Duration | Key Deliverable | ETA |
|-------|----------|----------------|-----|
| Phase 1: Foundation | 1.5 weeks | API clients, data models, tests | Week 2 |
| Phase 2: Core Pipeline | 3 weeks | End-to-end matching pipeline | Week 5 |
| Phase 3: Batch & Optimization | 2 weeks | Batch processing with caching | Week 7 |
| Phase 4: Testing & Validation | 2 weeks | 80%+ accuracy validated | Week 9 |
| Phase 5: Deployment | 1 week | Production-ready system | Week 10 |

**Total MVP Timeline**: **10 weeks** (2.5 months)

**Team Required**:
- 1 Backend Engineer (full-time)
- 1 AI/Prompt Engineer (weeks 3-5, part-time consultation after)
- 1 QA Engineer (weeks 8-9)
- 1 DevOps Engineer (week 10)
- 1 Data Analyst (weeks 8-9, for ground truth labeling)

---

## 8. Cost Estimates

### 8.1 Development Costs
- **Engineering**: 10 weeks × $8,000/week = **$80,000**
- **Infrastructure**: AWS/GCP for staging = **$500/month**

### 8.2 Operational Costs (Monthly)

**Scenario 1: No Caching (First Run)**
- Shipments: 5,000/month
- Cleanup: 5,000 × $0.0001 = **$0.50**
- Matching: 5,000 × $0.01 = **$50**
- Verification: 5,000 × $0.005 = **$25**
- **Total: ~$75/month**

**Scenario 2: With 50% Cache Hit Rate (Steady State)**
- Shipments: 5,000/month (2,500 cache hits, 2,500 new)
- Cleanup: 2,500 × $0.0001 = **$0.25**
- Matching: 2,500 × $0.01 = **$25**
- Verification: 2,500 × $0.005 = **$12.50**
- **Total: ~$38/month**

**Scenario 3: Scaling to Millions (1M shipments/month, 70% cache hit)**
- New shipments: 300,000
- Cleanup: 300k × $0.0001 = **$30**
- Matching: 300k × $0.01 = **$3,000**
- Verification: 300k × $0.005 = **$1,500**
- **Total: ~$4,530/month**

**Note**: DnB scraper costs handled separately by team.

---

## 9. Success Metrics & KPIs

### Primary Metrics
| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| **Match Accuracy** | 80%+ | Manual validation of random sample (200 records) |
| **Confidence Score Correlation** | 0.85+ | Correlation between LLM confidence and actual correctness |
| **Cache Hit Rate** | 50%+ (month 2) | Cache hits / total requests |
| **Processing Throughput** | 100+ shipments/hour | End-to-end pipeline timing |

### Secondary Metrics
| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| Coverage (Match Found Rate) | 70%+ | % of shipments with at least one match |
| High Confidence Match Rate | 60%+ | % of matches with score 80+ |
| API Error Rate | < 5% | Failed API calls / total calls |
| Average Processing Cost | < $0.02/shipment | Total API costs / shipments processed |

### Validation Methodology
1. **Ground Truth Dataset**: Manually label 500 diverse shipment records
2. **Stratified Sampling**: Include various company types, countries, name complexities
3. **Blind Review**: QA team validates matches without seeing LLM reasoning
4. **Continuous Monitoring**: Monthly audits of random samples post-deployment

---

## 10. Risks & Mitigation Strategies

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|------------|
| **LLM hallucinations create false matches** | Medium | High | - Two-stage validation (match + verify)<br>- Confidence thresholds<br>- Human review for low-confidence matches |
| **DnB scraper returns poor candidates** | Medium | High | - Log all DnB responses for audit<br>- Fallback to broader search if 0 candidates<br>- Feedback loop to improve scraper |
| **Cannot achieve 80% accuracy** | Low | High | - Extensive prompt engineering<br>- Few-shot learning with examples<br>- Hybrid approach (rules + LLM) |
| **OpenAI API rate limits or downtime** | Low | Medium | - Retry logic with exponential backoff<br>- Queue system for rate limiting<br>- Fallback to alternative models |
| **Cost overruns at scale** | Medium | Medium | - Aggressive caching strategy<br>- Use cheaper models where possible<br>- Monitor costs per shipment |
| **Non-English company names fail** | Medium | Medium | - Test with multilingual dataset<br>- Use multilingual models<br>- Specific prompts for non-Latin scripts |
| **Same-name different-entity edge cases** | High | Medium | - Rely on DnB's DUNS mapping<br>- Use all available context (country, industry, address)<br>- Flag ambiguous cases for review |

---

## 11. Assumptions & Dependencies

### Assumptions
1. **DnB scraper is reliable**: Returns 3-1000 candidates for most queries
2. **DUNS numbers are accurate**: DnB's mappings are the source of truth
3. **Shipment data quality**: At least company name + country are available
4. **Team has DnB access**: Scraper infrastructure already exists
5. **OpenAI API availability**: GPT-4o and GPT-4o-mini remain available and stable

### Dependencies
| Dependency | Owner | Critical Path | Status |
|-----------|-------|---------------|--------|
| DnB Scraper API documentation | Data Team | Yes | [To be confirmed] |
| Sample shipment data (1000+ records) | Operations Team | Yes | [To be confirmed] |
| OpenAI API access + billing | Engineering Team | Yes | [To be confirmed] |
| Database infrastructure (PostgreSQL) | DevOps Team | No (SQLite fallback) | [To be confirmed] |
| Ground truth labeling resources | Data Analyst | Yes (Phase 4) | [To be confirmed] |

---

## 12. Out of Scope (Future Phases)

### Post-MVP Enhancements
1. **Human-in-the-Loop Verification UI**
   - Web interface for reviewing low-confidence matches
   - Feedback loop to improve prompts
   - **ETA**: Q1 2026

2. **Real-Time API Service**
   - REST API for on-demand matching
   - Webhook support for async processing
   - **ETA**: Q2 2026

3. **Advanced ML Model**
   - Train custom model on verified matches
   - Reduce reliance on expensive LLM calls
   - **ETA**: Q3 2026

4. **Multi-Entity Resolution**
   - Detect subsidiaries and parent companies
   - Build company relationship graph
   - **ETA**: Q4 2026

5. **Performance Optimization**
   - Parallel processing
   - Async API calls
   - Redis caching
   - **ETA**: Q2 2026

---

## 13. Open Questions & Decisions Needed

| # | Question | Owner | Deadline | Status |
|---|----------|-------|----------|--------|
| 1 | What is the exact format of DnB scraper API response? | Data Team | Week 1 | Open |
| 2 | What fields are guaranteed in shipment data? | Operations | Week 1 | Open |
| 3 | Should we match subsidiaries to parent company or keep separate? | Product | Week 2 | Open |
| 4 | What is acceptable false positive vs false negative trade-off? | Business | Week 2 | Open |
| 5 | Do we need to support non-English company names in MVP? | Product | Week 1 | Open |
| 6 | What is budget approval for OpenAI API costs? | Finance | Week 1 | Open |
| 7 | PostgreSQL or SQLite for MVP caching? | DevOps | Week 2 | Open |

---

## 14. Appendices

### Appendix A: Sample Data Structures

**Input CSV Format**:
```csv
shipment_id,company_name,country,address,industry
SH001,Apple Inc. - Cupertino Logistics,USA,1 Apple Park Way,Electronics
SH002,上海通用电气有限公司,China,浦东新区,Manufacturing
SH003,Global Trading Ltd,UK,London EC1A,Import/Export
```

**DnB API Response (Expected)**:
```json
{
  "query": "Apple Inc",
  "candidates": [
    {
      "duns": "07-924-0842",
      "name": "Apple Inc.",
      "country": "Ireland",
      "address": "Hollyhill Industrial Estate, Cork",
      "industry": "Computer Manufacturing",
      "confidence": 0.95
    },
    {
      "duns": "00-111-2222",
      "name": "Apple Realty Corp",
      "country": "USA",
      "address": "123 Main St, New York",
      "industry": "Real Estate",
      "confidence": 0.45
    }
  ]
}
```

**Output JSON Format**:
```json
{
  "shipment_id": "SH001",
  "original_company_name": "Apple Inc. - Cupertino Logistics",
  "cleaned_company_name": "Apple Inc",
  "match_found": true,
  "matched_company": {
    "duns_number": "07-924-0842",
    "name": "Apple Inc.",
    "country": "Ireland",
    "address": "Hollyhill Industrial Estate, Cork",
    "industry": "Computer Manufacturing"
  },
  "confidence_score": 92,
  "match_type": "verified",
  "reasoning": "Strong match: same company name, electronics industry alignment, known international subsidiary relationship",
  "timestamp": "2025-10-16T14:32:18Z",
  "processing_time_seconds": 6.8,
  "cache_hit": false,
  "cost_estimate_usd": 0.0156
}
```

### Appendix B: Prompt Templates (Draft)

**Name Cleanup Prompt**:
```
You are a data cleaning assistant. Extract the core company name from the following text:

Input: "{raw_company_name}"

Instructions:
- Remove department names, divisions, or subsidiary indicators
- Expand common abbreviations (Corp → Corporation, Ltd → Limited)
- Remove special characters and extra whitespace
- Keep the essential legal entity name
- If multiple companies are mentioned, extract the primary one

Output only the cleaned company name, nothing else.
```

**Matching Prompt**:
```
You are an expert at matching company names. Given a shipment company and a list of candidate companies from Dun & Bradstreet, identify the best matches.

Shipment Company:
- Name: {cleaned_name}
- Country: {country}
- Address: {address}
- Industry: {industry}

Candidate Companies:
{json_list_of_candidates}

Task: Select the top 3 most likely matches. For each match, provide:
1. DUNS number
2. Confidence score (0-100)
3. Brief reasoning

Consider: name similarity, industry alignment, known subsidiaries, address proximity.
If no good match exists, return an empty list.

Output as JSON array.
```

---

## 15. Approval & Sign-off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Owner | [TBD] | _________ | __/__/__ |
| Engineering Lead | [TBD] | _________ | __/__/__ |
| Data Team Lead | [TBD] | _________ | __/__/__ |
| Finance/Budget Approver | [TBD] | _________ | __/__/__ |

---

**Document Version History**:
- v1.0 (Oct 16, 2025): Initial draft based on workflow diagram
- v2.0 (Oct 16, 2025): Comprehensive PRD with user stories, timeline, costs, and risks

**Next Steps**:
1. Review and approve PRD with stakeholders
2. Confirm open questions and dependencies
3. Assign team members to project
4. Kick off Phase 1 development
