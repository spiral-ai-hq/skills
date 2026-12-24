---
name: cpq-pricing-review
description: "Reviews and safely changes Salesforce CPQ (SBQQ) or Revenue Cloud price rules, price conditions and actions, product bundles, option constraints and quote templates: maps rule evaluation order, finds conflicts and broken bundles, builds a quote test matrix and checks changes in a sandbox before production. Use when the user asks to \"review our CPQ price rules\", \"why is this quote total wrong\", \"fix a bundle\", \"change a discount rule\" or \"audit Salesforce CPQ\"."
---

# CPQ pricing review

Use this for Salesforce CPQ (managed package namespace `SBQQ__`) and, with the object names swapped, Revenue Cloud pricing. It retrieves the configuration, explains it, finds problems and proves any change against a test matrix in a sandbox. It never changes production pricing records.

## Inputs

- Salesforce CLI (`sf`) authenticated to a **sandbox** (preferred) and, read-only, to production: `sf org list`.
- The question: a wrong quote (give the quote number), a planned change, or a general audit.
- Expected prices for test cases, from the price book or the pricing team.

## Step 1: retrieve before advising

Export to files (`--result-format csv`):

```bash
sf data query --target-org <alias> --result-format csv -q "SELECT Id, Name, SBQQ__Active__c, SBQQ__EvaluationEvent__c, SBQQ__EvaluationOrder__c, SBQQ__ConditionsMet__c, SBQQ__AdvancedCondition__c, SBQQ__TargetObject__c, SBQQ__LookupObject__c FROM SBQQ__PriceRule__c" > price_rules.csv
sf data query --target-org <alias> --result-format csv -q "SELECT Id, SBQQ__Rule__c, SBQQ__Index__c, SBQQ__Object__c, SBQQ__Field__c, SBQQ__Operator__c, SBQQ__FilterType__c, SBQQ__Value__c FROM SBQQ__PriceCondition__c" > price_conditions.csv
sf data query --target-org <alias> --result-format csv -q "SELECT Id, SBQQ__Rule__c, SBQQ__TargetObject__c, SBQQ__Field__c, SBQQ__Value__c, SBQQ__Formula__c, SBQQ__SourceVariable__c FROM SBQQ__PriceAction__c" > price_actions.csv
sf data query --target-org <alias> --result-format csv -q "SELECT Id, SBQQ__ConfiguredSKU__c, SBQQ__OptionalSKU__c, SBQQ__Feature__c, SBQQ__Required__c, SBQQ__Selected__c, SBQQ__Quantity__c, SBQQ__OptionalSKU__r.IsActive FROM SBQQ__ProductOption__c" > options.csv
sf data query --target-org <alias> --result-format csv -q "SELECT Id, Name, SBQQ__ConfiguredSKU__c, SBQQ__MinOptionCount__c, SBQQ__MaxOptionCount__c FROM SBQQ__ProductFeature__c" > features.csv
sf data query --target-org <alias> --result-format csv -q "SELECT Id, SBQQ__ConfiguredSKU__c, SBQQ__ConstrainedOption__c, SBQQ__ConstrainingOption__c, SBQQ__Type__c, SBQQ__Active__c FROM SBQQ__OptionConstraint__c" > constraints.csv
sf data query --target-org <alias> --result-format csv -q "SELECT Id, Name, SBQQ__Default__c FROM SBQQ__QuoteTemplate__c" > templates.csv
```

If a field errors (package version differences), run `sf sobject describe --sobject SBQQ__PriceRule__c` and use the names it shows. Also check for a Quote Calculator Plugin (Installed Package settings › Plugins) and custom Apex/flows on `SBQQ__Quote__c`/`SBQQ__QuoteLine__c`: they change totals outside price rules.

## Step 2: map the rules

For each active price rule: evaluation event (On Initialization, Before Calculate, On Calculate, After Calculate), evaluation order, conditions (with ConditionsMet All/Any/Custom), and the target field each action writes. The calculation sequence is event first, then evaluation order within the event.

Flag:

- Two or more active rules writing the **same target field** in the same event: the later one wins; check this is intended. Same event and same evaluation order = order is not guaranteed: High.
- A rule reading a field that a later-ordered rule writes (it reads the old value).
- Rules with no conditions (fire on every line) and rules whose conditions reference inactive products or fields that no longer exist.
- Inactive rules still referenced by documentation or by users' expectations.

## Step 3: bundles

Flag: required options pointing at inactive products; features whose MinOptionCount cannot be met by active options; option constraints that form a cycle (A requires B, B excludes A; or a dependency loop); options with quantity 0 and Required = true.

## Step 4: test matrix

Build 10 to 30 quotes covering: each bundle, each price rule's condition true and false, boundary quantities (tier edges), discounts at 0, typical and maximum, multi-currency if enabled. Columns: case ID, products, quantities, discounts, expected net total (from the pricing team or price book, never computed by guessing).

## Step 5: change safely

1. Write the change as a diff: record field before → after (or metadata diff for templates/flows).
2. Apply in a sandbox (`sf data update record --sobject SBQQ__PriceRule__c --record-id <Id> --values "SBQQ__EvaluationOrder__c=20" --target-org <sandbox>`), or with a data load file for many records.
3. Recalculate each test quote in the sandbox and record the totals before and after.
4. Every difference must be an intended one. Any unexpected change = stop and report.
5. Production: hand the diff and results to the user's release process (change set, DevOps Center, or data deployment tool). Never update production pricing records yourself.

## Output

```
# CPQ pricing review · <org> · <date>
## Rule map
| Event | Order | Rule | Conditions | Target field(s) | Active |
## Findings
| Severity | Area (rule/bundle/template) | Record | Problem | Effect on quotes | Fix |
## Test matrix
| Case | Products × qty | Discounts | Expected total | Sandbox before | Sandbox after | Match |
## Proposed change (diff)
| Object | Record | Field | Before | After |
```
