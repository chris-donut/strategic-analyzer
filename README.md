# Strategic Document Analyzer

An AI skill for analyzing multiple strategic markdown documents and answering custom questions with direct quotes, confidence scores, and a decision matrix.

## Features

- **Document Loading**: Recursively scans a directory for markdown files (max 10 files)
- **Custom Questions**: Accept 1-10 user-defined strategic questions
- **Confidence Scoring**: Each answer includes a confidence score (0-100%)
- **Direct Quotes**: Answers include exact quotes with source attribution
- **80% Threshold**: Only displays answers with 80%+ confidence
- **Decision Matrix**: Synthesizes findings into actionable recommendations
- **Combined Report**: Generates a structured markdown report

## Installation

Copy the `SKILL.md` file to your Claude Code skills directory:

```bash
mkdir -p ~/.config/amp/skills/strategic-analyzer
cp SKILL.md ~/.config/amp/skills/strategic-analyzer/
```

## Usage

1. Load the skill by typing `strategic-analyzer` or mentioning "analyze strategy docs"
2. Provide the path to a directory containing markdown files
3. Enter your strategic questions (1-10 questions)
4. Receive structured answers with confidence scores and a decision matrix

## Example

```
> analyze strategy docs

Please provide the path to the directory containing your strategic documents:
> /path/to/strategy-docs

[Document Inventory displayed]

Please provide your questions:
> 1. What are the key strategic priorities?
> 2. What risks have been identified?
> 3. What opportunities exist?

[Analysis with confidence scores, quotes, and decision matrix]
```

## Output Structure

1. **Document Inventory** - List of loaded files with summaries
2. **Questions Received** - Confirmed list of questions
3. **Structured Answers** - Each answer with confidence score, quotes, and reasoning
4. **Decision Matrix** - Factor/Assessment/Evidence/Recommendation table
5. **Overall Recommendation** - Final synthesis with trade-offs

## Confidence Scoring

| Score Range | Criteria |
|-------------|----------|
| 90-100% | Direct, explicit answer with multiple corroborating sources |
| 80-89% | Clear answer in one source with supporting context |
| 60-79% | Partial answer; some inference required |
| 40-59% | Limited evidence; significant inference required |
| 20-39% | Very limited evidence; mostly speculation |
| 0-19% | No relevant evidence found |

## License

MIT
