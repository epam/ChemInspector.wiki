# Introduction

This page describes the process of using Inspecto from rules management perspective. It contains information on the process of importing and configuring rules built in Inspecto.

# Installation

Install Inspecto NPM package

```
npm i --save inspecto
```

Inspecto provides three modules to use:

* `/inspecto` - Inspecto object and corresponded TS types.
* `/rules` - path to export rules.
* `/utils` - path to export util functions.


# Using Inspecto Rules

## Add dependencies to the code

To start using Inspecto and rules import required dependencies to the code

```ts
// Inpsecto itself
import { Inspecto } from "inspecto";
// Rules Manager to manage rules
import { RulesManager } from "inspecto/rules";
```

## Setup Rules List

Inspecto uses the following API method to apply rules to the chemical structure

```ts
applyRulesToStructure: (
  rules: Array<Rule<any>>,
  structure: Structure,
) => Promise<{
  validation: InspectoResults;
  structure: Structure;
}>;
```

First argument is a list of rules that is a simple array:

```ts
...
// Rules Manager to manage rules
import { RulesManager } from "inspecto/rules";  
 
const rules = RulesManager.getAllRules() // [...];
...
```

Since rules can mutate a structure, the order of rules might be important. This way of rules management provides flexibility. Also, there is possibility [Create new rule](https://github.com/epam/inspecto/blob/main/creating-new-rule.md) and provide it to the list.


```ts
...
// Rules Manager to manage rules
import { RulesManager } from "inspecto/rules";  
 
const rules = [RulesManager.getRuleByName("rule1"), ...RulesManager.getRuleByTags(["bond"])];
...
```


## Rules configuration


Each rule (including the custom one) has a capability of configuration, for example

* constants (calculations errors, thresholds and etc)
* feature flags (is rule mutates structure)
* etc

RulesManager provides API to update configuration in runtime via Rule entity's methods

```ts
// TConfig is a TS Generic that is defined on Rule creation
RulesManager.updateRuleConfig<TConfig>(rule, config);
```

New call of `Inspecto.applyRulesToStructure` method or `RulesManager.applyRule` will apply rule with update configuration.


