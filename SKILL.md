---
name: strategic-analyzer
description: "Analyze strategic documents and answer custom questions with direct quotes, confidence scores, and a decision matrix. Use when analyzing strategy docs, performing strategic analysis, or answering strategic questions. Triggers on: analyze strategy docs, strategic analysis, answer strategic questions."
---

# Strategic Document Analyzer

Reads multiple strategic MD files from a directory and answers custom questions with direct quotes, confidence scores, and a decision matrix.

## Step 1: Document Loading

### Accept Directory Path

Ask the user for the directory path containing strategic documents:

> "Please provide the path to the directory containing your strategic documents (markdown files)."

The user should provide an absolute or relative path to a directory.

### Find and Load Documents

1. **Recursively search** the provided directory for all `.md` files
2. Use the `glob` tool with pattern `{directory}/**/*.md` to find all markdown files
3. **Enforce 10 file limit**: If more than 10 markdown files are found, display an error:
   > "⚠️ Error: Found [X] markdown files, but the maximum allowed is 10. Please specify a directory with fewer documents or remove some files."
   
   Stop processing and ask the user to provide a different directory.
4. If 0 files are found, display:
   > "⚠️ Error: No markdown files (.md) found in the specified directory."

### Document Inventory

After loading documents, create a **Document Inventory** that lists each file with a brief summary:

```
## Document Inventory

| # | File | Summary |
|---|------|---------|
| 1 | `filename1.md` | Brief 1-sentence summary of content |
| 2 | `filename2.md` | Brief 1-sentence summary of content |
| ... | ... | ... |

**Total Documents Loaded:** X
```

Read each document using the `Read` tool and generate a concise 1-sentence summary capturing the document's main purpose or strategic focus.

Display the inventory to the user before proceeding to the next step.

## Step 2: Question Intake

### Accept Custom Questions

Ask the user for their strategic questions:

> "Please provide your questions as a numbered list (1-10 questions). Example:
> 1. What are the main risks identified?
> 2. What opportunities exist for growth?
> 3. How does this align with our current strategy?"

### Validation

Validate the user's input:

1. **Question count**: Ensure between 1 and 10 questions are provided
   - If 0 questions: 
     > "⚠️ Error: No questions provided. Please provide at least 1 question."
   - If more than 10 questions:
     > "⚠️ Error: You provided [X] questions, but the maximum allowed is 10. Please reduce your list."
2. **Non-empty strings**: Each question must contain actual text (not just whitespace or numbers)
   - If empty question detected:
     > "⚠️ Error: Question [#] appears to be empty. Please provide text for all questions."

### Confirmation Display

After parsing the questions, display them back to the user for confirmation:

```
## Questions Received

I will analyze the documents to answer the following questions:

1. [Question 1 text]
2. [Question 2 text]
3. [Question 3 text]
...

**Total Questions:** X

Proceeding with analysis...
```

Wait for the user to confirm or revise before proceeding to the next step.

## Step 3: Answer Generation with Confidence Scoring

### Analyze Documents for Each Question

For each question, systematically search through all loaded documents to find relevant information:

1. **Search for direct evidence**: Look for explicit statements, data, or conclusions that directly answer the question
2. **Identify supporting context**: Note any related information that adds nuance or context
3. **Extract direct quotes**: Pull exact quotes from the source documents (with file attribution)

### Answer Format

Present each answer in the following structured format:

```
### Q[#]: [Question text]

**Answer:** [Synthesized answer based on evidence found]

**Source Evidence:**
> "[Direct quote from document]"
> — *filename.md*

**Confidence Score:** [X]% 

**Reasoning:** [Brief explanation of why this confidence level was assigned]
```

### Confidence Score Calculation

Assign a confidence score (0-100%) based on these criteria:

| Score Range | Criteria |
|-------------|----------|
| 90-100% | Direct, explicit answer found with multiple corroborating sources |
| 80-89% | Clear answer found in one source with supporting context |
| 60-79% | Partial answer found; some inference required |
| 40-59% | Limited evidence; significant inference required |
| 20-39% | Very limited evidence; mostly speculation |
| 0-19% | No relevant evidence found |

### Confidence Threshold

**Only display answers with 80%+ confidence** in the main results.

For questions with confidence below 80%, display in a separate section:

```
### Insufficient Evidence

The following questions could not be answered with sufficient confidence:

**Q[#]: [Question text]**
- Confidence: [X]%
- Reason: [Explain why evidence was insufficient - e.g., "No documents addressed this topic" or "Only tangential references found"]
- Available evidence (if any): [Brief summary of what was found]
```

### Answer Section Output

After analyzing all questions, present the complete answers section:

```
## Structured Answers

[High-confidence answers (80%+) listed here]

---

### Insufficient Evidence

[Low-confidence questions listed here, if any]
```

## Step 4: Decision Matrix Generation

### Synthesize Answers into Decision Matrix

After completing the answer generation, create a decision matrix that synthesizes all findings into actionable recommendations.

### Matrix Format

Generate a markdown table with the following columns:

```
## Decision Matrix

| Factor | Assessment | Evidence | Recommendation |
|--------|------------|----------|----------------|
| [Key factor derived from questions] | [Brief assessment: Positive/Neutral/Negative/Mixed] | [Key quote or finding reference] | [Specific action recommendation] |
| ... | ... | ... | ... |
```

### Column Definitions

- **Factor**: A key consideration or decision criterion derived from the questions and document analysis
- **Assessment**: A brief categorical assessment (Positive, Neutral, Negative, or Mixed) with 1-2 word qualifier if needed
- **Evidence**: Reference to the most compelling evidence (quote snippet or document reference)
- **Recommendation**: A specific, actionable recommendation based on the evidence

### Overall Recommendation

After the matrix table, provide an overall recommendation:

```
### Overall Recommendation

**Recommendation:** [Clear, actionable recommendation in 1-2 sentences]

**Confidence Level:** [High/Medium/Low] ([X]%)

**Rationale:** [2-3 sentences explaining why this recommendation was reached based on the evidence]
```

Calculate the overall confidence as the weighted average of individual answer confidence scores, adjusted for:
- Number of high-confidence answers (80%+)
- Consistency of evidence across documents
- Presence of contradictory information

### Trade-offs and Considerations

Include a section discussing important trade-offs and considerations:

```
### Trade-offs and Considerations

| Trade-off | Upside | Downside | Mitigation |
|-----------|--------|----------|------------|
| [Decision or choice] | [Benefit] | [Risk or cost] | [How to address] |
| ... | ... | ... | ... |

**Key Considerations:**
- [Important consideration 1]
- [Important consideration 2]
- [Additional context or caveats]
```

## Step 5: Combined Output Report

### Final Report Structure

After completing all analysis steps, compile the complete report with all sections in the following order:

```
# Strategic Analysis Report

**Generated:** [Current date/time]
**Source Directory:** [Path provided by user]

---

## 1. Document Inventory

| # | File | Summary |
|---|------|---------|
| 1 | `filename1.md` | Brief 1-sentence summary of content |
| 2 | `filename2.md` | Brief 1-sentence summary of content |
| ... | ... | ... |

**Total Documents Loaded:** X

---

## 2. Questions Received

1. [Question 1 text]
2. [Question 2 text]
3. [Question 3 text]
...

**Total Questions:** X

---

## 3. Structured Answers

### Q1: [Question text]

**Answer:** [Synthesized answer]

**Source Evidence:**
> "[Direct quote]"
> — *filename.md*

**Confidence Score:** X%

**Reasoning:** [Explanation]

[Repeat for each high-confidence answer]

---

### Insufficient Evidence

[Questions with <80% confidence listed here]

---

## 4. Decision Matrix

| Factor | Assessment | Evidence | Recommendation |
|--------|------------|----------|----------------|
| [Factor 1] | [Assessment] | [Evidence] | [Recommendation] |
| ... | ... | ... | ... |

### Overall Recommendation

**Recommendation:** [Clear recommendation]

**Confidence Level:** [High/Medium/Low] (X%)

**Rationale:** [Explanation]

### Trade-offs and Considerations

| Trade-off | Upside | Downside | Mitigation |
|-----------|--------|----------|------------|
| [Trade-off 1] | [Upside] | [Downside] | [Mitigation] |
| ... | ... | ... | ... |

**Key Considerations:**
- [Consideration 1]
- [Consideration 2]

---

*Report generated by Strategic Document Analyzer*
```

### Optional: Save to File

After displaying the report, offer to save it:

> "Would you like me to save this analysis to a file? 
> Default filename: `strategy-analysis-[YYYY-MM-DD].md`"

If the user confirms:
1. Use the `create_file` tool to save the report
2. Use the filename `strategy-analysis-[YYYY-MM-DD].md` where `[YYYY-MM-DD]` is the current date
3. Confirm the file was saved:
   > "✅ Analysis saved to: `strategy-analysis-[YYYY-MM-DD].md`"

If the user declines or doesn't respond, proceed without saving.
