# Praxis Guide style guide

Project terms and rules that every page follows, on top of the built-in style rules. Page implementers and reviewers read this file. Keep one rule per bullet.

## Terms

- "Praxis" means the Rust-based proxy framework and runtime. It is a domain term; prose-check hits for this sense are false positives.
- "Praxis AI" means the AI gateway built on Praxis. Spell it exactly, with a space.
- "Praxis Policy Engine" (PPE) means the policy engine embedded by the `policy` filter. Use the full name on first mention in a page, then "the policy engine".
- "Praxis Grid" means the multi-region control plane. Always name it a technical preview.
- Product names are spelled exactly: Praxis, Praxis AI, Praxis Policy Engine, Praxis Grid.
- Persona names: "application developer", "gateway configurer", and "platform administrator".
- Capitalize Kubernetes kinds: Pod, ConfigMap, Secret, Service, Namespace, Deployment.

## Rules

- No em dash or en dash characters.
- AsciiDoc pages: one sentence per line.
- Versions and commits come from the baseline attributes, never typed.
- Task pages: a short paragraph on why, then numbered steps, then a `Check:` line with the expected result.
