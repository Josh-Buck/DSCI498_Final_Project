# Stakeholder evidence and decision context

## Intended stakeholder and decision

A pharmaceutical scientist reviewing predicted solubility to help prioritize compounds for laboratory testing.

This is the project's chosen decision scenario. No practitioner interviews or user study have been conducted.

## Practitioner-source findings

1. Kerns, Di, and Carter (2008), affiliated with Wyeth Research, describe solubility testing as supporting compound assessment, optimization, and compound selection. They explain that solubility depends on molecular structure and experimental conditions, including pH and temperature.

   Source: [In vitro solubility assays in drug discovery](https://pubmed.ncbi.nlm.nih.gov/18991584/)

2. Chung, Terry, and Smith's Assay Guidance Manual chapter describes solubility assessment during lead selection and optimization. Its solubility guidance discusses measurement across pH conditions and problems caused when compounds precipitate during other assays.

   Source: [ADME and PK assessment during lead selection and optimization](https://www.ncbi.nlm.nih.gov/books/NBK326710/)

## Implication for this project

Our inference from these sources is that useful model explanations should support scrutiny of predictions before experimental follow-up. An explanation that hides a known artificial dependency could leave an important model limitation undisclosed.

The synthetic marker has no physical meaning by construction. Its effect on predictions demonstrates model dependence, not a chemical mechanism. Real experimental conditions can legitimately affect solubility and must be distinguished from this artificial marker.

## What we can claim

The experiments measure model sensitivity, explanation retention, and approximation errors in a controlled audit.

They do not establish improved scientist understanding, trust, laboratory prioritization, or decision quality. Those outcomes require stakeholder evaluation beyond the current experiments.