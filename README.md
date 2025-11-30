# Scholarly Topic Extraction with LLM Evaluation

A systematic approach to building and evaluating prompts for extracting topics from academic texts using Claude API.

## Overview

This project implements an automated evaluation framework for prompt engineering, specifically designed to test and refine prompts that extract key topics from scholarly journal passages. The implementation demonstrates practical techniques for prompt optimization, automated testing, and performance measurement.

## Technical Implementation

### Architecture

```
┌─────────────────┐
│ Input Dataset   │
│ Generation      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Prompt Executor │◄─── Custom Prompt Template
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Automated       │
│ Evaluator       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Performance     │
│ Report (HTML)   │
└─────────────────┘
```

### Core Components

**1. Evaluation Framework** (`PromptEvaluator`)
- Automated test case generation from task specifications
- Concurrent test execution (configurable parallelism)
- LLM-based grading with reasoning explanations
- HTML report generation with performance metrics

**2. Prompt Design**
The final prompt incorporates several key principles:

- **Clear Task Definition**: Explicit instruction to extract only topics that appear in the text
- **Output Constraints**: Strict JSON format with no additional commentary
- **Few-Shot Learning**: Concrete example demonstrating expected input-output behavior
- **Edge Case Handling**: Instructions for empty results and error conditions
- **Structured Formatting**: XML-style tags for input demarcation

**3. Testing Infrastructure**
- Dataset generation: 3 synthetic test cases with scholarly passages
- Evaluation criteria: Format validation, content accuracy, completeness
- Scoring system: 0-10 scale with detailed reasoning
- Parallel execution: 3 concurrent workers for efficient testing

## Key Learnings

### Prompt Engineering Principles

**Precision Over Brevity**
Initial attempts with minimal instructions produced inconsistent outputs. The final prompt uses explicit constraints and negative instructions ("Do NOT include...") to eliminate common failure modes.

**Format Specification Matters**
Simply requesting "JSON output" is insufficient. The prompt explicitly states:
- No markdown code blocks
- No explanatory text before or after
- Exact array format with examples

**XML Tags for Context Separation**
Using `<text>...</text>` tags clearly demarcates the input passage from instructions, preventing the model from confusing task description with content to analyze.

**Few-Shot Example Placement**
Placing the example immediately before the actual task serves as a "priming" technique, improving format adherence in the actual output.

### Evaluation Methodology

**Automated Grading at Scale**
Rather than manual verification, the evaluation framework uses a second LLM call to grade outputs based on predefined criteria. This enables rapid iteration across multiple test cases.

**Multi-Dimensional Assessment**
The evaluator considers:
1. Structural correctness (valid JSON)
2. Content accuracy (topics actually present in text)
3. Completeness (no missed topics)
4. Precision (no hallucinated topics)

**Concurrent Testing**
With `max_concurrent_tasks=3`, the framework evaluates multiple prompts simultaneously, significantly reducing testing time while respecting API rate limits.

### Performance Results

- **Average Score**: 9.33/10 across 3 test cases
- **Format Compliance**: 100% (all outputs valid JSON)
- **Accuracy**: High precision in topic identification
- **Consistency**: No hallucinated topics or formatting errors

## Technical Stack

- **Language**: Python 3.14
- **LLM API**: Anthropic Claude (claude-haiku-4-5)
- **Key Libraries**:
  - `anthropic`: API client
  - `python-dotenv`: Environment configuration
  - `concurrent.futures`: Parallel execution
  
## Prompt Template

The final production-ready prompt follows this structure:

```
Role Definition → Clear Instructions → Format Constraints → 
Example (Input + Output) → Actual Task → Output Reminder
```

This ordering ensures the model has complete context before attempting the task, with format requirements reinforced at both the beginning and end of the prompt.

## Reproducibility

All evaluation results are persisted in two formats:
- `output.json`: Structured data with test inputs, outputs, scores, and reasoning
- `output.html`: Visual report with statistics and detailed breakdowns

This dual-output approach facilitates both programmatic analysis and human review.

## Insights for Production Systems

1. **Deterministic Evaluation**: Using `temperature=0.0` for grading ensures consistent scoring across runs
2. **Structured Output Parsing**: The `stop_sequences=["```"]` technique forces JSON output without markdown
3. **Rate Limit Management**: Configurable concurrency prevents API throttling while maintaining speed
4. **Separation of Concerns**: Task execution and evaluation are decoupled, allowing independent refinement

## Future Enhancements

- Expand test dataset to 50+ cases for statistical significance
- Implement A/B testing framework for prompt variations
- Add regression testing to catch performance degradation
- Explore chain-of-thought prompting for complex topic hierarchies

---

**Model Used**: Claude Haiku 4.5  
**Evaluation Framework**: Custom Python implementation with concurrent testing  
**Score Achieved**: 9.33/10 average across test suite