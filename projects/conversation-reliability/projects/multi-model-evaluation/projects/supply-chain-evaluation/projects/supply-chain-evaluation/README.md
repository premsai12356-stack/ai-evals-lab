
# Supply Chain AI Evaluation

**Project Type:** Voice AI and Structured Extraction Evaluation  
**Status:** Planned  
**Related Product:** SupplyChain Voice

## 1. Objective

Evaluate the reliability of an AI-powered shipment exception reporting system in warehouse environments.

## 2. Research Questions

- Can the system understand Telugu, Hindi, and English?
- Can it extract shipment quantities correctly?
- Can it identify damaged, missing, and excess items?
- Can it handle noisy warehouse environments?
- Does it ask clarification questions when information is incomplete?
- Does it apply business rules correctly?
- Does it distinguish AI extraction from rule-based fallback?

## 3. Evaluation Dimensions

1. Speech and Language Understanding
2. Quantity Extraction Accuracy
3. Purchase Order Identification
4. Multilingual Robustness
5. Noise Resilience
6. Business Rule Accuracy
7. Structured Output Validity
8. Human Review and Correction

## 4. Important Business Rules

- Damaged quantity must not exceed received quantity.
- If received quantity exceeds expected quantity, missing quantity must be zero and the difference must be flagged as overage.
- If AI extraction fails and rule-based extraction is used, the result must be labelled "Rule-based extraction (not AI)".

## 5. Planned Deliverables

- Evaluation dataset
- Multilingual test cases
- Edge-case test suite
- Extraction accuracy metrics
- Business-rule validation tests
- Error analysis
- Evaluation report

## 6. Evidence Policy

Synthetic transcripts must be labelled synthetic.

Do not claim real-world noise robustness without representative audio testing.

Do not present rule-based extraction as AI.

## 7. Current Status

Project structure created. Experiments not yet started.
