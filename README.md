# Interleaved Thinking Travel Agent

A travel planning agent built with [AWS Strands Agents SDK](https://github.com/strands-agents/sdk-python) that demonstrates **interleaved thinking** — a Claude 4 feature where the model reasons *between* tool calls, making its decision process visible and adaptive.

## What is Interleaved Thinking?

Traditional agent loop — reasoning is hidden:
```
Query → [hidden thinking] → tool call → tool result → [hidden thinking] → final answer
```

With interleaved thinking — reasoning appears between every tool call:
```
Query → thinking block → tool call → thinking block → tool call → thinking block → final answer
```

This matters most when tool results come back with surprises that require changing strategy mid-workflow. The model doesn't just execute a fixed plan — it re-evaluates after every result.

## The Demo

The notebook plans a weekend trip to Paris with two surprises built into the mock data:

1. **Weather returns heavy rain** — an outdoor-focused plan must pivot to indoor attractions
2. **Hotels are over budget** — accommodation must be replanned with alternatives

You run the same request twice — once with interleaved thinking enabled, once without — and compare how each handles the surprises.

## Prerequisites

- Python 3.10+
- AWS account with [Amazon Bedrock](https://aws.amazon.com/bedrock/) access
- Claude Sonnet 4.5 (`us.anthropic.claude-sonnet-4-5-20250929-v1:0`) enabled in your AWS region
- AWS credentials configured (`aws configure` or environment variables)

## Setup

```bash
pip install strands-agents strands-agents-tools
```

Then open `interleaved-thinking-travel-planner.ipynb` in Jupyter and run all cells.

## Key Configuration

```python
BedrockModel(
    model_id="us.anthropic.claude-sonnet-4-5-20250929-v1:0",
    temperature=1,        # Required when thinking is enabled
    max_tokens=8000,      # Must exceed budget_tokens
    additional_request_fields={
        "anthropic_beta": ["interleaved-thinking-2025-05-14"],
        "reasoning_config": {
            "type": "enabled",
            "budget_tokens": 5000
        }
    }
)
```

## What to Look For

Both runs handle the surprises correctly. The real difference is whether you can see the reasoning.

| Scenario | Without interleaved thinking | With interleaved thinking |
|---|---|---|
| Weather returns heavy rain | Correctly switches to indoor attractions — but no explanation shown | Reasoning block visible: "rain detected → switch to indoor attractions" before calling `get_top_attractions` |
| Hotel over budget | Correctly offers tiered alternatives — but the decision logic is hidden | Reasoning block visible: "$95 rejected → present hostels and near-budget hotels as alternatives" |
| Tool call sequencing | Weather checked first, attractions called last — but you can't see why | Reasoning explains why attractions wait for weather, and why hotel and restaurants run in parallel |
| Final itinerary | Coherent — surprises resolved | Coherent — surprises resolved, every decision explained inline |

## When to Use It

Interleaved thinking is most valuable when:
- Tool results can invalidate earlier assumptions
- Workflows need to branch based on what comes back
- You want the model's reasoning to be auditable, not just its final answer

For straightforward tasks where results are always predictable, the overhead isn't necessary.
