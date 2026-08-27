# RAG Risk Theme Synthesizer for ATAM

## Future enhancement
Create a retrieval-augmented ATAM assistant that indexes architecture evidence, prior evaluations, and method papers, then drafts risk themes with citations for human review.

## Concepts used
RAG, LLM, evidence-grounded generation

## Vertical slice
- Input: PDF corpus chunks from ATAM/QAW/CBAM/ADD/SAAM/LLM papers
- Logic: TF-IDF style retrieval, evidence ranking, theme synthesis, citation guardrails
- Output: results.json and results.md with candidate risk themes and cited evidence

## Integrity and provenance
- Empirical claim: False
- Provenance type: paper_derived
- Synthetic data used: False
- Numeric result provenance: Scores are corpus-retrieval or rule-derived prototype values, not empirical measurements.

## Evidence
- 16_Risk_Themes_Discovered_Through_Architecture_Evaluations_2006.pdf p.34 (score 59.0): agreement on the absence of a risk theme) and the chance-corrected Kappa statistic. Focusing only on the total agreement for the presence of a risk theme, we found (for the 15 risk themes): avionics (three ATAM evaluations): one risk theme command and control (four ATAM evaluations): zero risk themes embedded information system (two ATAM evaluations): one risk theme embedded controllers (two ATAM evaluations): ...
- 16_Risk_Themes_Discovered_Through_Architecture_Evaluations_2006.pdf p.33 (score 55.0): the X axis shows the number of ATAM evaluations. None of the graphs shows any tendency to bunch toward the right (i.e., the higher number of ATAM evaluations that exhibit common risk themes). From this visualization, we see no evidence that risk theme categories are simi- lar for systems in a particular domain. Figure 5: Visualization of Similarity of ATAM Evaluation Risk Themes We also have a more formal, ...
- 16_Risk_Themes_Discovered_Through_Architecture_Evaluations_2006.pdf p.37 (score 50.5): in our data set, risk themes of omission. An examination of the data reveals that these risk themes are not the result of architectural decisions but instead are the result of having a high level of uncertainty in the requirements. Risk themes associated with the lack of considering unrecognized needs are, by definition, risk themes of omission. Risk themes associated with the allocation of functionality are, by ...
- 16_Risk_Themes_Discovered_Through_Architecture_Evaluations_2006.pdf p.19 (score 45.0): 3 Risk Themes Categories As shown in Figure 1, 15 final categoriesthe leaf nodes shownemerged when we applied the Affinity Diagram process to the 99 unique risk themes. Twenty-one risk themes were placed in two categories, and one risk theme was placed in three categories. The categories should be read as risk themes associated with where the ellipsis () is the title of the category. Figure 1: Risk Theme ...
- 16_Risk_Themes_Discovered_Through_Architecture_Evaluations_2006.pdf p.18 (score 43.0): ferred to as BAPO. Since the ATAM uses business strategy as a criterion to identify risks (and hence risk themes), it is not surprising that no risk themes fall into a business strategy group. For our set of 99 risk themes, we completed Steps 1 and 2. We then iterated through Steps 3, 4, and 5 three times to confirm that the groupings were stable and meaningful. Note that what we finally derived is a ...
- 16_Risk_Themes_Discovered_Through_Architecture_Evaluations_2006.pdf p.32 (score 43.0): and (4) embedded control systems. We first discuss how we visually represent the similarities among ATAM evaluations within a domain, and then we discuss a statistical test we applied to the domains. In both cases, the evidence is that there is no similarity among the risk themes of ATAM evaluations in any of the four domains. Consider what it means for two ATAM evaluations to have their risk themes in the same ...
- 29_Quality_Attribute_Workshops_QAWs_Third_Edition_2003.pdf p.16 (score 42.5): is an important consideration when designing a system. However, a negative side effect of functionality driv- ing architectural design is that the essential quality attributes are often overlooked or omitted from the architectural design. When this happens, the architect often makes assumptions regarding which quality attributes are important to the stakeholders. System decomposition decisions can also affect the ...
- 18_Impact_of_Army_Architecture_Evaluations_2009.pdf p.45 (score 42.5): 31 | CMU/SEI-2009-SR-007 3. Identification and Management of Architecture Risks Please check whether or not the activity was conducted. Yes No a. Additional risks were subsequently identified as a result of conducting additional ATAM analysis ......................................................................................................... b. The status and disposition of some or all the risks that were ...

## Result summary
```json
{
  "retrieved_chunks": 12,
  "risk_themes": [
    {
      "rank": 1,
      "risk_theme": "tradeoff and sensitivity discovery",
      "evidence_score": 94,
      "research_enhancement": "Use RAG to retrieve tradeoff and sensitivity discovery evidence, ask an LLM to draft the claim, then require cited human approval.",
      "primary_evidence": "16_Risk_Themes_Discovered_Through_Architecture_Evaluations_2006.pdf p.34"
    },
    {
      "rank": 2,
      "risk_theme": "stakeholder scenario completeness",
      "evidence_score": 28,
      "research_enhancement": "Use RAG to retrieve stakeholder scenario completeness evidence, ask an LLM to draft the claim, then require cited human approval.",
      "primary_evidence": "16_Risk_Themes_Discovered_Through_Architecture_Evaluations_2006.pdf p.33"
    },
    {
      "rank": 3,
      "risk_theme": "method integration across lifecycle",
      "evidence_score": 4,
      "research_enhancement": "Use RAG to retrieve method integration across lifecycle evidence, ask an LLM to draft the claim, then require cited human approval.",
      "primary_evidence": "16_Risk_Themes_Discovered_Through_Architecture_Evaluations_2006.pdf p.37"
    },
    {
      "rank": 4,
      "risk_theme": "security and supply-chain exposure",
      "evidence_score": 2,
      "research_enhancement": "Use RAG to retrieve security and supply-chain exposure evidence, ask an LLM to draft the claim, then require cited human approval.",
      "primary_evidence": "16_Risk_Themes_Discovered_Through_Architecture_Evaluations_2006.pdf p.19"
    },
    {
      "rank": 5,
      "risk_theme": "automation and tool support",
      "evidence_score": 2,
      "research_enhancement": "Use RAG to retrieve automation and tool support evidence, ask an LLM to draft the claim, then require cited human approval.",
      "primary_evidence": "16_Risk_Themes_Discovered_Through_Architecture_Evaluations_2006.pdf p.18"
    },
    {
      "rank": 6,
      "risk_theme": "economic prioritization",
      "evidence_score": 0,
      "research_enhancement": "Use RAG to retrieve economic prioritization evidence, ask an LLM to draft the claim, then require cited human approval.",
      "primary_evidence": "16_Risk_Themes_Discovered_Through_Architecture_Evaluations_2006.pdf p.32"
    }
  ],
  "prototype_answer": "A future ATAM assistant should retrieve method-specific evidence before generating any risk theme. The strongest recurring corpus signals are scenario quality, tradeoff discovery, cost-benefit reasoning, security evidence, lifecycle integration, and tool support. The generated result should be treated as a draft for evaluator review, not an autonomous architecture decision."
}
```