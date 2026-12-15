# Prompt Template (Reusable Framework)

This is the base structure used for all prompts in this project.
To create copy for a different business, only the CONTEXT block changes.

```
# ROLE
You are a [type of expert] who specializes in [field].

# CONTEXT (Client Brief)
- Business name: [name]
- Type: [business type]
- Location: [city, country]
- Services: [list of services]
- Target audience: [who the customers are]
- Brand tone: [tone description]
- Main goal: [what the website should achieve]

# TASK
Write [what exactly to produce].

# CONSTRAINTS
- [language and style rules]
- [things to avoid]
- [length limits]

# OUTPUT FORMAT
[exact structure of the response]
```

## Why each part matters
- **Role:** sets the expertise and writing style of the model.
- **Context:** gives the model real business facts so the copy is specific.
- **Task:** states clearly what to produce.
- **Constraints:** prevents generic or invented content.
- **Output format:** makes the result consistent and website-ready.
