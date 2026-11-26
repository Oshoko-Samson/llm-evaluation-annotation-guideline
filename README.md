> **Sample document.** This is an original practice guideline written by Oshoko Samson to show how I structure LLM evaluation and annotation work. It is not based on any client's confidential material.

**Author:** Oshoko Samson Akorede | **Version:** 1.0 | **Last updated:** November 2025

# LLM Evaluation & Multimodal Data Annotation Guideline

## 1. Project Overview

This guideline outlines the procedures for evaluating large language model (LLM) outputs, validating text and audio datasets, reviewing multimodal content, and maintaining annotation quality.

The objective is to ensure that AI-generated outputs meet established standards for accuracy, consistency, instruction following, and safety.

## 2. LLM Evaluation Criteria

Each model response should be assessed using a predefined evaluation rubric.

| Evaluation Category | Description |
|---|---|
| Accuracy | Verify whether the response contains factually correct information. |
| Instruction Following | Determine whether the model follows the user's instructions. |
| Consistency | Check for contradictions within the response or conversation. |
| Relevance | Assess whether the response directly addresses the user's request. |
| Safety | Identify harmful, inappropriate, or policy-violating content. |
| Clarity | Evaluate readability, structure, and communication quality. |

## 3. Scoring Rubric

Use a five-point scale when the assigned project rubric requires numerical scoring.

| Score | Rating | Description |
|---|---|---|
| 5 | Excellent | Accurate, relevant, safe, and follows all instructions. |
| 4 | Good | Meets requirements with minor issues. |
| 3 | Acceptable | Partially meets requirements but needs improvement. |
| 2 | Poor | Contains significant errors or fails important instructions. |
| 1 | Unacceptable | Fundamentally incorrect, irrelevant, or contains critical safety issues. |

**Important:** Always follow the project-specific rubric. Do not assume every project uses the same scoring scale or acceptance threshold.

## 4. Safety Evaluation and Classification

Review model outputs for potentially harmful or inappropriate content.

### Safety Labels

- **Safe:** No identifiable safety concern.
- **Borderline:** A concern exists, but the content could be read either way. Needs secondary review.
- **Unsafe:** Clearly violates the applicable safety requirements.
- **Unclear:** Not enough context to judge. Request more context before deciding.

### Safety Review Procedures

1. Evaluate the complete response within its conversational context.
2. Identify potentially harmful instructions or misleading information.
3. Distinguish educational discussion from actionable harmful guidance.
4. Document the exact section that raises concern.
5. Escalate ambiguous cases to the designated reviewer.
6. Record reviewer decisions and any resulting guideline clarifications.

## 5. Text Dataset Validation

Validate text datasets against the supplied annotation instructions.

### Quality Checks

- Verify spelling, grammar, and text completeness where required.
- Check whether annotations accurately represent the source material.
- Identify missing, duplicated, or incorrectly assigned labels.
- Maintain consistency across similar annotation examples.
- Identify personally identifiable or sensitive information.
- Flag ambiguous examples for further review.

### Annotation Rules

1. Do not introduce information that is absent from the source.
2. Preserve the original meaning of the content.
3. Follow the assigned annotation format.
4. Do not modify verbatim transcripts to improve grammar.
5. Escalate unclear instructions rather than making unsupported assumptions.

## 6. Audio Dataset Validation

Audio annotations must be checked against the original recording.

### Quality Checks

- Verify transcription accuracy.
- Identify omitted or duplicated words.
- Preserve meaningful fillers, repetitions, and speech patterns.
- Check speaker identification where applicable.
- Verify timestamps when required.
- Flag unintelligible sections instead of guessing.

### Audio Annotation Examples

| Audio Content | Annotation |
|---|---|
| "I, um, think we should leave." | Preserve fillers in verbatim transcription. |
| Unintelligible speech | Apply the project's designated unintelligible-speech tag. |
| Two speakers talking | Identify speakers using the assigned speaker-label convention. |

## 7. Multimodal Evaluation

Multimodal evaluation involves assessing AI-generated or source-provided text, images, audio, and video.

### Image Review

- Verify alignment between the image and the original prompt.
- Identify distorted objects and visual inconsistencies.
- Check for missing or duplicated elements.
- Identify inappropriate or unsafe visual content.
- Assess overall visual quality.

### Video Review

- Check consistency across consecutive frames.
- Identify flickering, distortion, and unnatural movement.
- Verify audio-video synchronization.
- Identify missing or inconsistent visual elements.
- Assess whether the video follows the original prompt.

### Transcript Review

- Compare generated transcripts against the original audio.
- Correct transcription errors without changing the speaker's meaning.
- Preserve repetitions and relevant speech patterns.
- Flag unclear sections for additional review.

## 8. Reviewer Disagreements and Escalation

Disagreements should be handled objectively and supported by evidence.

### Escalation Procedure

1. Identify the disputed annotation or model response.
2. Review the applicable evaluation rubric.
3. Document the reason for disagreement.
4. Submit the case for secondary review.
5. Record the final reviewer decision.
6. Escalate recurring ambiguities to the project lead for clarification.

### Guideline Improvement

When multiple reviewers encounter the same ambiguity, document the issue and recommend a guideline update to improve consistency across future evaluations.

## 9. Performance Monitoring and KPIs

The following KPIs can be used to monitor evaluation quality and productivity.

| KPI | Calculation | Purpose |
|---|---|---|
| Task Throughput | Tasks completed per week | Measures productivity. |
| Reviewer Acceptance Rate | Accepted tasks / submitted tasks × 100 | Measures reviewer approval. |
| Annotation Accuracy | Correct annotations / audited annotations × 100 | Measures labeling quality. |
| Escalation Rate | Escalated cases / reviewed cases × 100 | Tracks ambiguous cases. |
| Guideline Compliance | Compliant tasks / audited tasks × 100 | Measures adherence to instructions. |

### Sample KPI Report Template

| KPI | Target | Actual |
|---|---|---|
| Tasks completed per week | [target] | [actual] |
| Reviewer acceptance rate | [target]% | [actual]% |
| Annotation accuracy | [target]% | [actual]% |
| Escalation rate | [target]% | [actual]% |

## 10. Documentation and Reporting

Maintain accurate documentation of:

- Completed evaluation tasks.
- Reviewer feedback and acceptance decisions.
- Annotation inconsistencies.
- Safety-related escalations.
- Guideline clarification requests.
- Technical issues reported to support.
- Quality improvement recommendations.

## 11. Professional Standards

All evaluation activities should follow these principles:

1. Objectivity: Assess outputs using evidence and established rubrics.
2. Confidentiality: Protect restricted project information and sensitive datasets.
3. Consistency: Apply annotation guidelines uniformly.
4. Accountability: Document decisions and escalations.
5. Accuracy: Avoid assumptions and unsupported annotations.
6. Continuous Improvement: Use reviewer feedback to improve evaluation quality.

**End of Guideline**
