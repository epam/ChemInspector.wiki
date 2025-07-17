# Introduction

This page describes the process of using Inspecto from a rules management perspective. It contains information on importing and configuring rules in Inspecto.

# Installation

Install the Inspecto NPM package:

```
npm i --save inspecto
```

Inspecto provides three main modules:

* `inspecto` - Inspecto object and corresponding TypeScript types.
* `inspecto/rules` - Exports for rules and rules management.
* `inspecto/utils` - Utility functions.

# Using Inspecto Rules

## Import dependencies

To start using Inspecto and its rules, import the required dependencies:

```ts
// Inspecto main object
import { Inspecto } from "inspecto";
// RulesManager to manage rules
import { RulesManager } from "inspecto/rules";
```

## Setup Rules List

Inspecto provides the following API method to apply rules to a chemical structure:

```ts
Inspecto.applyRulesToStructure(
  rules: Array<Rule<any>>,
  structure: Structure | string,
): Promise<{
  validation: InspectoResults;
  structure: Structure;
}>;
```

- `rules`: An array of rules (see below for how to obtain them).
- `structure`: Either a `Structure` object or a string (KET or other supported format). If a string is provided, Inspecto will convert it internally.

Example of getting all rules:

```ts
import { RulesManager } from "inspecto/rules";

const rules = RulesManager.getAllRules();
```

You can also select rules by name or tags:

```ts
const rules = [
  RulesManager.getRuleByName("Valence"),
  ...RulesManager.getRuleByTags(["bond"]),
];
```

> **Note:** Since rules can mutate a structure, the order of rules may be important. You can also [create a new rule](https://github.com/epam/inspecto/blob/main/creating-new-rule.md) and add it to the list.

## Applying Rules

To apply rules to a structure:

```ts
const result = await Inspecto.applyRulesToStructure(rules, structure);

// result.validation contains the validation results
// result.structure contains the (possibly mutated) structure
```

## Rules Configuration

Each rule (including custom ones) can be configured at runtime. For example:

- Constants (calculation errors, thresholds, etc.)
- Feature flags (e.g., whether the rule mutates the structure)

To update a rule's configuration:

```ts
// TConfig is a TypeScript generic defined for each rule
RulesManager.updateRuleConfig<TConfig>(rule, config);
```

The next call to `Inspecto.applyRulesToStructure` or `RulesManager.applyRule` will use the updated configuration.

---

**Summary of changes:**
- `Inspecto` is an object, not a class, and is imported from the main package.
- The main API is `Inspecto.applyRulesToStructure(rules, structure)`.
- Rules are managed and configured via `RulesManager`.
- The structure can be a KET string or a `Structure` object.
- Rule configuration is updated at runtime via `RulesManager.updateRuleConfig`.

