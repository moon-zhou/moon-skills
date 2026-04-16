---
name: your-skill-name
description: Use when the user asks for ..., when ... fails, or when ... needs a repeatable workflow.
---

# Your Skill Title

One sentence on the core behavior. Focus on the decision or recovery pattern, not generic background.

## When to Use

- The user asks for ...
- The task shows symptoms such as ...
- The workflow needs a repeatable approach for ...

## When Not to Use

- This is not for ...
- If the issue is actually ..., use a different workflow.

## Required Inputs

- `input_name`: what the skill needs
- `other_input`: optional context or parameter

## Success Criteria

- Define the end state clearly.
- Define what must be verified before claiming success.
- Define what to report if the task still fails.

## Workflow

1. Do the first attempt with the default path.

2. Stop if it succeeds.

3. Treat these as decision or fallback signals:

- error text
- timeout condition
- missing output

1. Switch to the fallback or alternate path.

2. Verify the result with an explicit check.

3. Report success or failure with concrete details.

## Error Handling

- State what should happen on the first common failure.
- State what should happen on the second common failure.
- State what must never be claimed without verification.

## Common Mistakes

- Calling success too early.
- Repeating the same failing step instead of switching strategy.
- Misclassifying one type of failure as another.

## Command Template

```bash
# Primary path
your-command-here

# Fallback path
your-fallback-command-here

# Verify
your-verification-command-here
```

## Example

Input:

- `input_name=value`

Expected behavior:

1. Try the primary path once.
2. Switch only when the fallback signals appear.
3. Verify the result.
4. Report what worked or why it failed.
