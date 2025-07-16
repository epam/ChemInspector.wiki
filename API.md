This page contains information of core methods Inspecto API and RulesManager API. The full API might be found in the repository.


# Inspecto

## convertFileContentToStructure

Converts file content of `MOL` and `SMILES` files into `Structure`.

```ts
/**
 * @param {string} fileContent 
 * @returns {Promise<Structure>}
 */
```

## structureToKet

Converts `Structure` (data model representation) back into `KET` format.

```ts
/**
 * @param {Structure} structure 
 * @returns {string}
 */
```

## applyRulesToStructure

Applies list of `Rules` to `Structure`. Returns set of result from `RulesManager.applyRule` method and mutated `Structure`.

```ts
/**
 * @param {Array<Rule<TConfig>>} rules 
 * @param {Structure>} structure 
 * @returns {Promise<{validation: InspectoResults, structure: Structure}>}
 */
```

# RulesManager

## applyRule

Applies one rule to `Structure`.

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




