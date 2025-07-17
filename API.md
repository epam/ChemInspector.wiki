This page contains information about the core methods of the Inspecto API and RulesManager API. The full API can be found in the repository.

# Inspecto

## convertFileContentToStructure

Converts file content of `MOL` or `SMILES` files into a [`Structure`](https://github.com/epam/inspecto/blob/main/inspecto/models/Structure.ts) data model.

```ts
/**
 * @param {string} fileContent - MOL, SMILES, or KET file content
 * @returns {Promise<Structure>} - Parsed Structure instance
 */
```

## structureToKet

Converts a [`Structure`](https://github.com/epam/inspecto/blob/main/inspecto/models/Structure.ts) (data model representation) back into KET format (as a JSON string).

```ts
/**
 * @param {Structure} structure - Structure instance
 * @returns {string} - KET format string
 */
```

## applyRulesToStructure

Applies a list of `Rule` objects to a [`Structure`](https://github.com/epam/inspecto/blob/main/inspecto/models/Structure.ts) or a string (MOL/SMILES/KET). Returns a set of results from `RulesManager.applyRule` and the (possibly mutated) Structure.

```ts
/**
 * @param {Array<Rule<any>>} rules - List of rules to apply
 * @param {Structure | string} structure - Structure instance or file content
 * @returns {Promise<{ validation: InspectoResults, structure: Structure }>} - Validation results and updated structure
 */
```

# RulesManager

## applyRule

Applies a single rule to a [`Structure`](https://github.com/epam/inspecto/blob/main/inspecto/models/Structure.ts).

```ts
/**
 * @param {Rule<any>} rule - Rule to apply
 * @param {Structure} structure - Structure instance
 * @returns {RulesValidationResults[]} - List of validation results
 */
```

## getAllRules

Gets all registered rules as an array.

```ts
/**
 * @returns {Array<Rule<any>>} - All registered rules
 */
```

## createRule<TConfig>

Creates a new `Rule` that will be registered in Inspecto (at runtime) and can be used further.

```ts
/**
 * @param {string} name - Rule name
 * @param {RuleAlgorithm<TConfig> | typeof BaseRule<TConfig>} algorithm - Rule logic
 * @param {TConfig} config - Rule configuration
 * @param {string[]} [tags] - Optional tags
 * @param {string} [description] - Optional description
 * @returns {Rule<TConfig>} - The created rule
 */
```

## updateRuleConfig<TConfig>

Updates an existing rule's configuration (partial update allowed).

```ts
/**
 * @param {Rule<TConfig>} rule - Rule to update
 * @param {Partial<TConfig>} config - Partial config to merge
 * @returns {void}
 */
```

## getRuleByName

Returns a `Rule` found by name, or `null` if not found.

```ts
/**
 * @param {string} ruleName - Name of the rule
 * @returns {Rule<any> | null} - The rule or null
 */
```

## getRulesByTags

Returns a list of `Rule` objects found by tags added on rule creation.

```ts
/**
 * @param {string[]} tags - Tags to search for
 * @returns {Array<Rule<any>>} - Rules with matching tags
 */
```

## getRulesMeta

Returns meta information about all rules (name, tags, description).

```ts
/**
 * @returns {Array<Pick<Rule<any>, "name" | "tags" | "description">>} - Meta info for all rules
 */
```


