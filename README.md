<!-- SPDX-License-Identifier: Apache-2.0 -->

# Snack Alchemist

**Experimental food R&D playground**

Snack Alchemist explores flavor, texture, preservation, and playful transformation through small simulations, documented batches, and deliberately bounded experiments.

This is a workshop—not a product catalog, validated food-safety program, nutrition authority, or production recipe database.

## Repository role

Snack Alchemist is independent from the BLOOMCORE organismal repositories. It shares a clear documentation grammar—role, boundaries, evidence, and license lookup—without inheriting BLOOMCORE terminology, claims, or authority.

## Workshop philosophy

- Play is a valid way to discover a better question.
- Transparency beats borrowed authority.
- Bad ideas are allowed when their assumptions and risks are visible.
- Negative results are useful results.
- If an experiment is fun, it should also be inspectable and repeatable.

## Begin here

1. Read [`EXPERIMENT_SAFETY.md`](EXPERIMENT_SAFETY.md) before handling or tasting experimental food.
2. Use [`docs/EXPERIMENT_RECORD_TEMPLATE.md`](docs/EXPERIMENT_RECORD_TEMPLATE.md) to record a batch.
3. Treat simulations as idea generators, not predictions of safety or commercial performance.

## Experiment lifecycle

```mermaid
flowchart LR
  Q["Question"] --> H["Bounded hypothesis"]
  H --> P["Safety and allergen review"]
  P --> B["Documented batch or simulation"]
  B --> O["Observation"]
  O --> D{"Disposition"}
  D -->|repeat| H
  D -->|retain| R["Versioned record"]
  D -->|reject| X["Failure note"]
```

## What may live here

- flavor and texture simulations;
- freeze-drying or dehydration experiment records;
- data-first notebooks and scripts;
- small models exploring tradeoffs;
- negative results and failure notes; and
- strange ideas presented with transparent assumptions.

## What is excluded

- unqualified food-safety advice;
- claims that a simulation validates an edible process;
- unlabeled allergen exposure;
- production, manufacturing, shelf-life, or regulatory claims without appropriate evidence; and
- unsupported nutrition or health claims.

## Evidence standard

Every result should distinguish:

- **simulation:** a computational exploration;
- **observation:** something recorded during a specific batch;
- **repeat:** a result observed again under declared conditions;
- **external evidence:** a cited source or qualified evaluation; and
- **unknown:** a question the current experiment cannot answer.

An interesting result is not automatically safe, reproducible, nutritious, scalable, or commercially viable.

## Current repository status

The current repository is documentation-only. No runnable experiment code, validated recipes, batch data, or production process is present yet.

## License

The verified repository license is **Apache License 2.0**. See [`LICENSE`](LICENSE). The earlier README referred to an MIT/Apache dual license, but no MIT license text or file was present; this documentation follows the license actually supplied with the repository.

Copyright and attribution notices must be preserved as required by Apache-2.0.

Some snacks are engineered. Some are discovered. Some are accidents worth recording before anyone tries them twice.
