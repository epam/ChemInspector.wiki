This page contains information of core methods Inspecto API and RulesManager API. The full API might be found in the repository.


# Inspecto

## convertFileContentToStructure

Converts file content of `MOL` and `SMILES` files into [`Structure`](https://github.com/epam/inspecto/blob/main/inspecto/models/Structure.ts).

```ts
/**
 * @param {string} fileContent 
 * @returns {Promise<Structure>}
 */
```

## structureToKet

Converts [`Structure`](https://github.com/epam/inspecto/blob/main/inspecto/models/Structure.ts) (data model representation) back into `KET` format.

```ts
/**
 * @param {Structure} structure 
 * @returns {string}
 */
```

## applyRulesToStructure

Applies list of `Rules` to [`Structure`](https://github.com/epam/inspecto/blob/main/inspecto/models/Structure.ts). Returns set of result from `RulesManager.applyRule` method and mutated [`Structure`](https://github.com/epam/inspecto/blob/main/inspecto/models/Structure.ts).

```ts
/**
 * @param {Array<Rule<TConfig>>} rules 
 * @param {Structure>} structure 
 * @returns {Promise<{validation: InspectoResults, structure: Structure}>}
 */
```

# RulesManager

## applyRule

Applies one rule to [`Structure`](https://github.com/epam/inspecto/blob/main/inspecto/models/Structure.ts).

```ts
/**
 * @param {Rule<TConfig>} rules
 * @param {Structure>} structure 
 * @returns {RulesValidationResults[]}
 */
```

## getAllRules

Gets all rules as array of rules.

```ts
/**
 * @returns {Array<Rule<TConfig>>}
 */
```

## createRule<TConfig>

Creates new `Rule` that will be registered in Inpsecto (in `runtime`) and might be used further.

```ts
/**
 * @param {string} name
 * @param {RuleAlgorithm<TConfig>} algorithm 
 * @param {TConfig} config
 * @param {string[]>} [tags]
 * @param {string>} [description] 
 * @returns {Rule<TConfig>}
 */
```

## updateRuleConfig<TConfig>

Updates existing rule's configuration.

```ts
/**
 * @param {Rule<TConfig>} rule
 * @param {TConfig} config 
 * @returns {void}
 */
```

## getRuleByName

Returns `Rule` found by name.

```ts
/**
 * @param {string} ruleName
 * @returns {Rule<TConfig> | null}
 */
```

## getRulesByTags

Returns list of `Rules` found by tags added on rules creation.

```ts
/**
 * @param {string[]} tags
 * @returns {Rule<TConfig>[]}
 */
```

## getRulesMeta

Additional method that returns meta information.

```ts
/**
 * @returns {Array<Pick<Rule<TConfig>, "name" | "tags" | "description">>}
 */
```


