<div align="center">

# Libak Dynamic SOQL: JavaScript API Reference

[← Back to README](README.md) · [Developer Guide](libak_dinamicSOQL_developer_guide.md) · [Apex API Reference](libak_DynamicSOQL.md)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Send the Query to Apex](#send-the-query-to-apex)
- [DynamicSOQL](#dynamicsoql)
- [DynamicSOQLFunction](#dynamicsoqlfunction)
- [DynamicSOQLConditionBlock](#dynamicsoqlconditionblock)
- [DynamicSOQLCondition](#dynamicsoqlcondition)
- [DynamicSOQLOrderBy](#dynamicsoqlorderby)
- [DynamicSOQLGroupBy](#dynamicsoqlgroupby)

## Overview

The JavaScript API is an almost complete mirror of the [Apex API](libak_DynamicSOQL.md). It builds the JSON representation of your query, which you send to the backend to process. This means you can build your query on the frontend and run it on the backend.

It also lets you build your query granularly: you can prepare different parts of the query separately. For example, you can use `DynamicSOQLConditionBlock` and `DynamicSOQLCondition` to prepare the JSON representation of your filters, and then build the `WHERE` clause on the backend.

The classes are exported by the `c/soql` LWC module:

```javascript
import {
    DynamicSOQL,
    DynamicSOQLConditionBlock,
    DynamicSOQLCondition,
    DynamicSOQLFunction,
    DynamicSOQLOrderBy,
    DynamicSOQLGroupBy
} from 'c/soql';
```

| JavaScript class | Apex class | Represents |
|---|---|---|
| [`DynamicSOQL`](#dynamicsoql) | `libak_DynamicSOQL` | The main class that represents a SOQL query. |
| [`DynamicSOQLCondition`](#dynamicsoqlcondition) | `libak_DynamicSOQLCondition` | One part of a `WHERE` clause in the form `<FieldName> <operator> <value>`. |
| [`DynamicSOQLConditionBlock`](#dynamicsoqlconditionblock) | `libak_DynamicSOQLConditionBlock` | Combines conditions or nested blocks with `AND` / `OR`. |
| [`DynamicSOQLFunction`](#dynamicsoqlfunction) | `libak_DynamicSOQLFunction` | A SOQL function, for example `COUNT(Id) alias`. |
| [`DynamicSOQLGroupBy`](#dynamicsoqlgroupby) | `libak_DynamicSOQLGroupBy` | A `GROUP BY` clause, used to build aggregate queries. |
| [`DynamicSOQLOrderBy`](#dynamicsoqlorderby) | `libak_DynamicSOQLOrderBy` | An `ORDER BY` clause. |

> [!NOTE]
> The JavaScript classes only hold data. There is no `stringify()` in JavaScript; the SOQL string is built and validated in Apex.

## Quick Start

### Build a regular query

```javascript
const soql = new DynamicSOQL('Account')
    .withField('Id')
    .withField('Name')
    .withConditions(
        new DynamicSOQLConditionBlock('AND')
        .addCondition(new DynamicSOQLCondition('Name', '=', 'Some Account Name'))
    )
    .withOrderBy(new DynamicSOQLOrderBy(['Name', 'Id']))
    .withSubQuery(
        'Contacts',
        new DynamicSOQL('Contact')
        .withField('FirstName')
        .withField('Email')
        .withConditions(
            new DynamicSOQLConditionBlock('AND')
            .addCondition(new DynamicSOQLCondition('Email', '!=', null))
        )
    );
```

### Build an aggregate query

```javascript
const soql = new DynamicSOQL('Opportunity')
    .withField('StageName')
    .withFunction(new DynamicSOQLFunction('SUM', 'Amount', 'amount'))
    .withFunction(new DynamicSOQLFunction('COUNT', 'Id', 'oppCount'))
    .withFunction(new DynamicSOQLFunction('AVG', 'Amount', 'avgAmount'))
    .withGroupBy(
        new DynamicSOQLGroupBy(['StageName'])
        .withHaving(
            new DynamicSOQLConditionBlock('AND')
            .addCondition(new DynamicSOQLCondition(
                new DynamicSOQLFunction('SUM','Amount'), '>', 190)
            )
        )
    );
```

## Send the Query to Apex

Serialize the query with `JSON.stringify` and pass it to an Apex method. In Apex, rebuild it with [`libak_DynamicSOQL.Factory.build(String)`](libak_DynamicSOQL.md#libak_dynamicsoqlfactory):

```javascript
import getRecords from '@salesforce/apex/MyController.getRecords';

const records = await getRecords({ soqlJson: JSON.stringify(soql) });
```

```apex
public with sharing class MyController {
    @AuraEnabled
    public static List<SObject> getRecords(String soqlJson) {
        libak_DynamicSOQL soql = Soql.factory.build(soqlJson);
        return Database.query(soql.stringify());
    }
}
```

> [!WARNING]
> `Factory.build(String)` sets the field path constructor only on the top-level query. A deserialized subquery (or a `DynamicSOQL` used as a condition value) that has its own conditions has no field path constructor, so `stringify()` throws a `NullPointerException`.

`MyController` is an example name; `Soql.factory` is the factory from the [Developer Guide](libak_dinamicSOQL_developer_guide.md#step-2-create-the-factory). Use [`infoToFLSCheck()`](libak_DynamicSOQL.md#infotoflscheck) to check field-level security before running the query.

## DynamicSOQL

`class` · mirrors `libak_DynamicSOQL`

### Constructor

#### `new DynamicSOQL(sObjectName)`

| Parameter | Type | Description |
|---|---|---|
| `sObjectName` | `String` | API name of the sObject. |

```javascript
const soql = new DynamicSOQL('Account');
```

### Methods

All methods are instance methods and return the current `DynamicSOQL`, so calls can be chained.

#### `withField(fieldName)`

Adds a field to the `SELECT` statement.

| Parameter | Type | Description |
|---|---|---|
| `fieldName` | `String` | Field API name or relationship path. |

- **Returns:** `DynamicSOQL`

```javascript
new DynamicSOQL('Contact')
    .withField('Id')
    .withField('Account.Name')
    .withField('OwnerId');
```

#### `withFunction(dynamicSOQLFunction)`

Adds a function, such as `COUNT(Id) recordsCount`, to the `SELECT` statement.

| Parameter | Type | Description |
|---|---|---|
| `dynamicSOQLFunction` | [`DynamicSOQLFunction`](#dynamicsoqlfunction) | The function to add. |

- **Returns:** `DynamicSOQL`

```javascript
new DynamicSOQL('Account')
    .withFunction(new DynamicSOQLFunction('COUNT', ''));
```

#### `withSubQuery(relationshipName, subQuery)`

Adds a subquery.

| Parameter | Type | Description |
|---|---|---|
| `relationshipName` | `String` | Child relationship name, such as `Contacts`. |
| `subQuery` | [`DynamicSOQL`](#dynamicsoql) | The query for the child object. |

- **Returns:** `DynamicSOQL`

```javascript
new DynamicSOQL('Account')
    .withField('Name')
    .withSubQuery(
        'Contacts',
        new DynamicSOQL('Contact')
        .withField('Id')
    );
```

#### `withConditions(conditionBlock)`

Sets the condition block for the `WHERE` clause.

| Parameter | Type | Description |
|---|---|---|
| `conditionBlock` | [`DynamicSOQLConditionBlock`](#dynamicsoqlconditionblock) | The conditions to apply. |

- **Returns:** `DynamicSOQL`

```javascript
new DynamicSOQL('Account')
    .withField('Id')
    .withConditions(
        new DynamicSOQLConditionBlock('AND')
        .addCondition(new DynamicSOQLCondition('Name', '=', 'Test'))
        .addCondition(new DynamicSOQLCondition('CreatedDate', '<', new Date()))
    );
```

#### `withGroupBy(groupBy)`

Sets the `GROUP BY` clause.

| Parameter | Type | Description |
|---|---|---|
| `groupBy` | [`DynamicSOQLGroupBy`](#dynamicsoqlgroupby) | The grouping, with an optional `HAVING` clause. |

- **Returns:** `DynamicSOQL`

```javascript
new DynamicSOQL('Opportunity')
    .withField('StageName')
    .withFunction(new DynamicSOQLFunction('SUM', 'Amount', 'amount'))
    .withGroupBy(
        new DynamicSOQLGroupBy(['StageName'])
        .withHaving(
            new DynamicSOQLConditionBlock('AND')
            .addCondition(new DynamicSOQLCondition(
                new DynamicSOQLFunction('SUM','Amount'), '>', 190)
            )
        )
    );
```

#### `withOrderBy(orderBy)`

Sets the `ORDER BY` clause.

| Parameter | Type | Description |
|---|---|---|
| `orderBy` | [`DynamicSOQLOrderBy`](#dynamicsoqlorderby) | The ordering. |

- **Returns:** `DynamicSOQL`

```javascript
new DynamicSOQL('Account')
    .withField('Name')
    .withOrderBy(new DynamicSOQLOrderBy(['Name']));
```

#### `withOffset(offsetNumber)`

Adds an `OFFSET` clause.

| Parameter | Type | Description |
|---|---|---|
| `offsetNumber` | `Number` | Number of rows to skip. |

- **Returns:** `DynamicSOQL`

```javascript
new DynamicSOQL('Account')
    .withField('Id')
    .withOffset(0)
    .withLimit(10);
```

#### `withLimit(limitNumber)`

Adds a `LIMIT` clause.

| Parameter | Type | Description |
|---|---|---|
| `limitNumber` | `Number` | Maximum number of rows to return. |

- **Returns:** `DynamicSOQL`

```javascript
new DynamicSOQL('Account')
    .withField('Id')
    .withLimit(10);
```

## DynamicSOQLFunction

`class` · mirrors `libak_DynamicSOQLFunction`

### Constructor

#### `new DynamicSOQLFunction(functionName, fieldName, alias)`

| Parameter | Type | Description |
|---|---|---|
| `functionName` | `String` | SOQL function name, such as `COUNT` or `SUM`. |
| `fieldName` | `String` | Optional. The field the function applies to. |
| `alias` | `String` | Optional. The alias for the result. |

```javascript
const soqlFunction = new DynamicSOQLFunction('COUNT', 'Id', 'recordsCount');
```

## DynamicSOQLConditionBlock

`class` · mirrors `libak_DynamicSOQLConditionBlock`

### Constructor

#### `new DynamicSOQLConditionBlock(operator)`

| Parameter | Type | Description |
|---|---|---|
| `operator` | `String` | `AND` or `OR`. |

```javascript
const conditionBlock = new DynamicSOQLConditionBlock('AND');
```

### Methods

All methods are instance methods and return the current block.

#### `addCondition(condition)`

Adds a condition to the current block.

| Parameter | Type | Description |
|---|---|---|
| `condition` | [`DynamicSOQLCondition`](#dynamicsoqlcondition) | The condition to add. |

- **Returns:** `DynamicSOQLConditionBlock`

```javascript
const conditionBlock = new DynamicSOQLConditionBlock('AND')
    .addCondition(new DynamicSOQLCondition('Name', '=', 'Test_1'));
```

#### `addConditionBlock(conditionBlock)`

Adds a nested condition block to the current one, so you can build conditions like `(condition OR condition) AND condition`.

| Parameter | Type | Description |
|---|---|---|
| `conditionBlock` | [`DynamicSOQLConditionBlock`](#dynamicsoqlconditionblock) | The block to nest. |

- **Returns:** `DynamicSOQLConditionBlock`

```javascript
const conditionBlock = new DynamicSOQLConditionBlock('AND')
    .addCondition(new DynamicSOQLCondition('Name', '=', 'Test1'))
    .addConditionBlock(
        new DynamicSOQLConditionBlock('OR')
        .addCondition(new DynamicSOQLCondition('Phone', '=', '12345'))
        .addCondition(new DynamicSOQLCondition('Phone', '=', '123456'))
    );
```

#### `switchOperator(operator)`

Changes the logical operator.

| Parameter | Type | Description |
|---|---|---|
| `operator` | `String` | `AND` or `OR`. |

- **Returns:** `DynamicSOQLConditionBlock`

```javascript
const conditionBlock = new DynamicSOQLConditionBlock('AND');
conditionBlock.switchOperator('OR');
```

## DynamicSOQLCondition

`class` · mirrors `libak_DynamicSOQLCondition`

### Constructor

#### `new DynamicSOQLCondition(fieldName, operator, value)`

| Parameter | Type | Description |
|---|---|---|
| `fieldName` | `String` \| [`DynamicSOQLFunction`](#dynamicsoqlfunction) | Field API name (or path, such as `Account.Name`), or a function for `HAVING` clauses. |
| `operator` | `String` | One of `=`, `!=`, `<`, `<=`, `>`, `>=`, `LIKE`, `IN`, `NOT IN`, `INCLUDES`, `EXCLUDES`. Add `:` for a bind variable, such as `IN:`. |
| `value` | `Any` | A primitive, a `Date`, an array of values, or another `DynamicSOQL` for a semi-join. `null` or omitted means `null`. |

```javascript
const booleanCondition  = new DynamicSOQLCondition('IsDeleted', '=', false);
const numberCondition   = new DynamicSOQLCondition('Amount', '>=', 100);
const dateCondition     = new DynamicSOQLCondition('CreatedDate', '>=', new Date());
const functionCondition = new DynamicSOQLCondition(new DynamicSOQLFunction('COUNT', 'Id'), '>', 10);
const stringCondition   = new DynamicSOQLCondition('Name', '=', "It's a string");
const arrayCondition    = new DynamicSOQLCondition('Name', 'IN', ['It\'s a string', 'It\'s another string']);
const soqlAsCondition   = new DynamicSOQLCondition('AccountId', 'IN',
    new DynamicSOQL('Account')
    .withField('Id')
    .withConditions(
        new DynamicSOQLConditionBlock('AND')
        .addCondition(new DynamicSOQLCondition('Industry', '=', 'Government'))
    )
);
```

## DynamicSOQLOrderBy

`class` · mirrors `libak_DynamicSOQLOrderBy`

### Constructor

#### `new DynamicSOQLOrderBy(orderByFields, isDESC, isNullsFirst)`

| Parameter | Type | Description |
|---|---|---|
| `orderByFields` | `String[]` | Field API names. |
| `isDESC` | `Boolean` | Optional, default `false`. Sort in descending order. |
| `isNullsFirst` | `Boolean` | Optional, default `false`. Put nulls first. |

- **Throws:** `Error` if `orderByFields` isn't an array.

```javascript
const orderBy = new DynamicSOQLOrderBy(['Name', 'Id'], true, true);
```

## DynamicSOQLGroupBy

`class` · mirrors `libak_DynamicSOQLGroupBy`

### Constructor

#### `new DynamicSOQLGroupBy(fieldGroupByList)`

| Parameter | Type | Description |
|---|---|---|
| `fieldGroupByList` | `String[]` | Field API names to group by. |

- **Throws:** `Error` if `fieldGroupByList` isn't an array.

```javascript
const groupBy = new DynamicSOQLGroupBy(['StageName']);
```

### Methods

#### `withHaving(conditionBlock)`

Adds a `HAVING` clause to the `GROUP BY` clause.

| Parameter | Type | Description |
|---|---|---|
| `conditionBlock` | [`DynamicSOQLConditionBlock`](#dynamicsoqlconditionblock) | The `HAVING` conditions. |

- **Returns:** `DynamicSOQLGroupBy`

```javascript
const groupBy = new DynamicSOQLGroupBy(['Name'])
    .withHaving(
        new DynamicSOQLConditionBlock('AND')
        .addCondition(new DynamicSOQLCondition(new DynamicSOQLFunction('COUNT', 'Name'), '>', 10))
    );
```
