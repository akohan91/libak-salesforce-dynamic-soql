<div align="center">

# Libak Dynamic SOQL: Apex API Reference

[← Back to README](README.md) · [Developer Guide](libak_dinamicSOQL_developer_guide.md) · [JavaScript API Reference](libak_DynamicSOQL_JS_API.md)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [libak_DynamicSOQL](#libak_dynamicsoql)
- [libak_DynamicSOQL.Factory](#libak_dynamicsoqlfactory)
- [Field Path Interfaces](#field-path-interfaces)
- [libak_DynamicSOQLFunction](#libak_dynamicsoqlfunction)
- [libak_DynamicSOQLConditionBlock](#libak_dynamicsoqlconditionblock)
- [libak_DynamicSOQLCondition](#libak_dynamicsoqlcondition)
- [libak_DynamicSOQLOrderBy](#libak_dynamicsoqlorderby)
- [libak_DynamicSOQLGroupBy](#libak_dynamicsoqlgroupby)
- [Exceptions](#exceptions)

## Overview

libak_DynamicSOQL is a flexible library for retrieving data from Salesforce with Apex and JavaScript. It takes an object-oriented approach to building SOQL queries, which makes complex queries easier to build and maintain.

Key features:

| | Feature | Description |
|---|---|---|
| 🧱 | **Apex API** | A fully object-oriented API: each part of the query is represented by an object. |
| 🌐 | **JavaScript API** | Build the JSON representation of a query on the frontend, then send it to the backend to process. See the [JavaScript API Reference](libak_DynamicSOQL_JS_API.md). |
| 🎛️ | **Granular control** | Prepare parts of the query separately. For example, build only the filters with `libak_DynamicSOQLConditionBlock` and `libak_DynamicSOQLCondition`, then build the `WHERE` clause on the backend. |
| 🛡️ | **Security** | Values are escaped on the backend to prevent SOQL injection. |
| ⚙️ | **Functionality** | Simple queries, aggregate queries, subqueries, and more. |

The library contains these classes:

| Class | Represents |
|---|---|
| [`libak_DynamicSOQL`](#libak_dynamicsoql) | The main class that represents a SOQL query. |
| [`libak_DynamicSOQLCondition`](#libak_dynamicsoqlcondition) | One part of a `WHERE` clause in the form `<FieldName> <operator> <value>`. |
| [`libak_DynamicSOQLConditionBlock`](#libak_dynamicsoqlconditionblock) | Combines conditions or nested condition blocks into logical blocks with `AND` / `OR`. |
| [`libak_DynamicSOQLFunction`](#libak_dynamicsoqlfunction) | A SOQL function, for example `COUNT(Id) alias`. |
| [`libak_DynamicSOQLGroupBy`](#libak_dynamicsoqlgroupby) | A `GROUP BY` clause, used to build aggregate queries. |
| [`libak_DynamicSOQLOrderBy`](#libak_dynamicsoqlorderby) | An `ORDER BY` clause. |

## Prerequisites

To stringify `WHERE` and `HAVING` clauses, a query needs an implementation of [`libak_DynamicSOQL.ISobjectFieldPathConstructable`](#field-path-interfaces). The library doesn't ship one; the [demo-app](demo-app/main/default/classes) folder contains `FieldPathConstructor` and `SobjectFieldPath`, which you can use as-is.

The examples below use the `Soql` helper class from demo-app:

```apex
public with sharing class Soql {
    public static libak_DynamicSOQL.Factory factory = new libak_DynamicSOQL.Factory(
        new FieldPathConstructor()
    );
}
```

> [!WARNING]
> A query created with `new libak_DynamicSOQL(...)` has no field path constructor. Calling `stringify()` on it works for `SELECT` items, `ORDER BY`, `LIMIT`, and `OFFSET`, but throws a `NullPointerException` as soon as it has conditions. Create queries with [`libak_DynamicSOQL.Factory`](#libak_dynamicsoqlfactory) or call [`withFieldPathConstructor`](#withfieldpathconstructorisobjectfieldpathconstructable-fieldpathconstructor).

## Quick Start

### Build a regular query

```apex
libak_DynamicSOQL soql = Soql.factory.build(Account.SObjectType)
    .withField('Id')
    .withField('Name')
    .withConditions(
        new libak_DynamicSOQLConditionBlock('AND')
        .addCondition(new libak_DynamicSOQLCondition('Name', '=', 'Some Account Name'))
    )
    .withOrderBy(new libak_DynamicSOQLOrderBy(new List<String>{'Name', 'Id'}))
    .withSubQuery(
        'Contacts',
        Soql.factory.build(Contact.SObjectType)
        .withField('FirstName')
        .withField('Email')
        .withConditions(
            new libak_DynamicSOQLConditionBlock('AND')
            .addCondition(new libak_DynamicSOQLCondition('Email', '!=', (String)null))
        )
    );

System.debug(soql.stringify());
/* Output (line breaks added manually):
    SELECT Id,Name,(
        SELECT FirstName,Email
        FROM Contacts
        WHERE (Email != null)
    )
    FROM Account
    WHERE (Name = 'Some Account Name')
    ORDER BY Name,Id ASC NULLS LAST
*/
```

### Build an aggregate query

```apex
libak_DynamicSOQL soql = Soql.factory.build(Opportunity.SObjectType)
    .withField('StageName')
    .withFunction(new libak_DynamicSOQLFunction('SUM', 'Amount', 'amount'))
    .withFunction(new libak_DynamicSOQLFunction('COUNT', 'Id', 'oppCount'))
    .withFunction(new libak_DynamicSOQLFunction('AVG', 'Amount', 'avgAmount'))
    .withGroupBy(
        new libak_DynamicSOQLGroupBy(new List<String>{'StageName'})
        .withHaving(
            new libak_DynamicSOQLConditionBlock('AND')
            .addCondition(new libak_DynamicSOQLCondition(
                new libak_DynamicSOQLFunction('SUM','Amount'), '>', 190)
            )
        )
    );

System.debug(soql.stringify());
/* Output (line breaks added manually):
    SELECT StageName,
        SUM(Amount) amount,
        COUNT(Id) oppCount,
        AVG(Amount) avgAmount
    FROM Opportunity
    GROUP BY StageName
        HAVING (SUM(Amount) > 190)
*/
```

## libak_DynamicSOQL

`public with sharing class`

The main class that represents a SOQL query. All builder methods return the current instance, so calls can be chained.

### Constructors

| Constructor | Description |
|---|---|
| `libak_DynamicSOQL(String sObjectName)` | Creates a query for the sObject with the given API name. |

```apex
libak_DynamicSOQL soql = new libak_DynamicSOQL('Account');
```

> [!TIP]
> Prefer [`libak_DynamicSOQL.Factory.build`](#libak_dynamicsoqlfactory), which also sets the field path constructor.

### Methods

All methods are instance methods.

#### `withFieldPathConstructor(ISobjectFieldPathConstructable fieldPathConstructor)`

Sets the field path constructor used to stringify conditions. It has no effect if a constructor is already set.

| Parameter | Type | Description |
|---|---|---|
| `fieldPathConstructor` | `libak_DynamicSOQL.ISobjectFieldPathConstructable` | Resolves field paths to `DescribeFieldResult`. |

- **Returns:** `libak_DynamicSOQL`

```apex
libak_DynamicSOQL soql = new libak_DynamicSOQL('Account')
    .withFieldPathConstructor(new FieldPathConstructor());
```

#### `withField(String fieldName)`

Adds a field to the `SELECT` statement.

| Parameter | Type | Description |
|---|---|---|
| `fieldName` | `String` | Field API name or relationship path, such as `Owner.Name`. |

- **Returns:** `libak_DynamicSOQL`

```apex
System.debug(
    Soql.factory.build(Account.SObjectType)
    .withField('Id')
    .withField('Name')
    .withField('OwnerId')
    .stringify()
); // SELECT Id,Name,OwnerId FROM Account
```

#### `withFunction(libak_DynamicSOQLFunction function)`

Adds a function, such as `COUNT(Id) recordsCount`, to the `SELECT` statement.

| Parameter | Type | Description |
|---|---|---|
| `function` | [`libak_DynamicSOQLFunction`](#libak_dynamicsoqlfunction) | The function to add. |

- **Returns:** `libak_DynamicSOQL`

```apex
System.debug(
    Soql.factory.build(Account.SObjectType)
    .withFunction(new libak_DynamicSOQLFunction('COUNT', ''))
    .stringify()
); // SELECT COUNT() FROM Account
```

#### `withSubQuery(String relationshipName, libak_DynamicSOQL subQuery)`

Adds a subquery. The subquery inherits this query's field path constructor if it doesn't have one.

| Parameter | Type | Description |
|---|---|---|
| `relationshipName` | `String` | Child relationship name, such as `Contacts`. |
| `subQuery` | `libak_DynamicSOQL` | The query for the child object. |

- **Returns:** `libak_DynamicSOQL`

```apex
System.debug(
    Soql.factory.build(Account.SObjectType)
    .withField('Name')
    .withSubQuery(
        'Contacts',
        Soql.factory.build(Contact.SObjectType)
        .withField('Id')
    ).stringify()
); // SELECT Name,(SELECT Id FROM Contacts) FROM Account
```

#### `withConditions(libak_DynamicSOQLConditionBlock conditionBlock)`

Sets the condition block for the `WHERE` clause.

| Parameter | Type | Description |
|---|---|---|
| `conditionBlock` | [`libak_DynamicSOQLConditionBlock`](#libak_dynamicsoqlconditionblock) | The conditions to apply. |

- **Returns:** `libak_DynamicSOQL`

```apex
System.debug(
    Soql.factory.build(Account.SObjectType)
    .withField('Id')
    .withConditions(
        new libak_DynamicSOQLConditionBlock('AND')
        .addCondition(new libak_DynamicSOQLCondition('Name', '=', 'Test'))
        .addCondition(new libak_DynamicSOQLCondition('CreatedDate', '>', Date.newInstance(2022, 01, 01)))
    ).stringify()
); // SELECT Id FROM Account WHERE (Name = 'Test' AND CreatedDate > 2022-01-01)
```

#### `withGroupBy(libak_DynamicSOQLGroupBy groupBy)`

Sets the `GROUP BY` clause.

| Parameter | Type | Description |
|---|---|---|
| `groupBy` | [`libak_DynamicSOQLGroupBy`](#libak_dynamicsoqlgroupby) | The grouping, with an optional `HAVING` clause. |

- **Returns:** `libak_DynamicSOQL`

```apex
System.debug(
    Soql.factory.build(Opportunity.SObjectType)
    .withField('StageName')
    .withFunction(new libak_DynamicSOQLFunction('SUM', 'Amount', 'amount'))
    .withGroupBy(
        new libak_DynamicSOQLGroupBy(new List<String>{'StageName'})
        .withHaving(
            new libak_DynamicSOQLConditionBlock('AND')
            .addCondition(new libak_DynamicSOQLCondition(
                new libak_DynamicSOQLFunction('SUM','Amount'), '>', 190)
            )
        )
    ).stringify()
); // SELECT StageName,SUM(Amount) amount FROM Opportunity GROUP BY StageName HAVING (SUM(Amount) > 190)
```

#### `withOrderBy(libak_DynamicSOQLOrderBy orderBy)`

Sets the `ORDER BY` clause.

| Parameter | Type | Description |
|---|---|---|
| `orderBy` | [`libak_DynamicSOQLOrderBy`](#libak_dynamicsoqlorderby) | The ordering. |

- **Returns:** `libak_DynamicSOQL`

```apex
System.debug(
    Soql.factory.build(Account.SObjectType)
    .withField('Name')
    .withOrderBy(new libak_DynamicSOQLOrderBy(new List<String>{'Name'}))
    .stringify()
); // SELECT Name FROM Account ORDER BY Name ASC NULLS LAST
```

#### `withOffset(Integer offsetNumber)`

Adds an `OFFSET` clause.

| Parameter | Type | Description |
|---|---|---|
| `offsetNumber` | `Integer` | Number of rows to skip. |

- **Returns:** `libak_DynamicSOQL`

```apex
System.debug(
    Soql.factory.build(Account.SObjectType)
    .withField('Id')
    .withOffset(0)
    .withLimit(10)
    .stringify()
); // SELECT Id FROM Account LIMIT 10 OFFSET 0
```

#### `withLimit(Integer limitNumber)`

Adds a `LIMIT` clause.

| Parameter | Type | Description |
|---|---|---|
| `limitNumber` | `Integer` | Maximum number of rows to return. |

- **Returns:** `libak_DynamicSOQL`

```apex
System.debug(
    Soql.factory.build(Account.SObjectType)
    .withField('Id')
    .withLimit(10)
    .stringify()
); // SELECT Id FROM Account LIMIT 10
```

#### `infoToFLSCheck()`

Collects the objects and fields used in the `SELECT` fields, functions, subqueries, `WHERE`, and `ORDER BY` clauses, for a field-level security check.

- **Returns:** `Map<String, Set<String>>` in the format `sObjectApiName => Set<String>{fieldApiName}`

```apex
System.debug(
    Soql.factory.build(Account.SObjectType)
    .withFunction(new libak_DynamicSOQLFunction('COUNT', 'Id'))
    .withField('Name')
    .withSubQuery(
        'Contacts',
        Soql.factory.build(Contact.SObjectType)
        .withField('Id')
        .withField('FirstName')
    )
    .withConditions(
        new libak_DynamicSOQLConditionBlock('AND')
        .addCondition(new libak_DynamicSOQLCondition('Phone', '=', '12345'))
    )
    .withOrderBy(new libak_DynamicSOQLOrderBy(new List<String>{'Industry'}))
    .infoToFLSCheck()
);
/*
{
    Account={Id, Industry, Name, Phone},
    Contact={FirstName, Id}
}
*/
```

> [!NOTE]
> Fields used only in `GROUP BY` or `HAVING` aren't included in the result.

#### `stringify()`

Builds the SOQL string.

- **Returns:** `String`
- **Throws:** `libak_DynamicSOQL.DynamicSOQLException` if the sObject doesn't exist or a subquery's relationship name isn't a child relationship of the sObject. Also see the exceptions thrown by [condition](#libak_dynamicsoqlcondition) and [condition block](#libak_dynamicsoqlconditionblock) `stringify`.

```apex
Soql.factory.build(Account.SObjectType)
    .withField('Id')
    .withSubQuery('Contacts', Soql.factory.build(Contact.SObjectType).withField('Id'))
    .stringify(); // SELECT Id,(SELECT Id FROM Contacts) FROM Account
```

## libak_DynamicSOQL.Factory

`public class` · nested in `libak_DynamicSOQL`

Creates `libak_DynamicSOQL` instances that share one field path constructor.

### Constructors

| Constructor | Description |
|---|---|
| `Factory(ISobjectFieldPathConstructable fieldPathConstructor)` | Creates a factory that sets `fieldPathConstructor` on every query it builds. |

### Methods

#### `build(SObjectType sObjectType)`

Creates a query for the given sObject type.

| Parameter | Type | Description |
|---|---|---|
| `sObjectType` | `SObjectType` | The sObject to query, such as `Account.SObjectType`. |

- **Returns:** `libak_DynamicSOQL`

```apex
libak_DynamicSOQL soql = Soql.factory.build(Account.SObjectType);
```

#### `build(String dynamicSOQLjson)`

Deserializes a query from JSON, for example a query built with the [JavaScript API](libak_DynamicSOQL_JS_API.md).

| Parameter | Type | Description |
|---|---|---|
| `dynamicSOQLjson` | `String` | The JSON representation of a `libak_DynamicSOQL`. |

- **Returns:** `libak_DynamicSOQL`

```apex
libak_DynamicSOQL soql = Soql.factory.build(soqlJson);
List<SObject> records = Database.query(soql.stringify());
```

## Field Path Interfaces

Both interfaces are nested in `libak_DynamicSOQL`. Implement them to tell the library how to resolve a field path (such as `Account.Name`) to its field describe.

| Interface | Method | Description |
|---|---|---|
| `libak_DynamicSOQL.ISobjectFieldPathConstructable` | `ISobjectFieldPath construct(String sobjectApiName, String fieldPath)` | Creates an `ISobjectFieldPath` for a field path on an sObject. |
| `libak_DynamicSOQL.ISobjectFieldPath` | `Schema.DescribeFieldResult targetFieldDescribe()` | Returns the describe of the field the path points to. |

```apex
public with sharing class FieldPathConstructor implements libak_DynamicSOQL.ISobjectFieldPathConstructable {
    public libak_DynamicSOQL.ISobjectFieldPath construct(String sobjectApiName, String fieldPath) {
        return new SobjectFieldPath(sobjectApiName, fieldPath);
    }
}
```

## libak_DynamicSOQLFunction

`public with sharing class`

Represents a SOQL function in a `SELECT` or `HAVING` clause.

### Constructors

| Constructor | Example | Result |
|---|---|---|
| `libak_DynamicSOQLFunction(String functionName)` | `new libak_DynamicSOQLFunction('COUNT')` | `COUNT()` |
| `libak_DynamicSOQLFunction(String functionName, String fieldName)` | `new libak_DynamicSOQLFunction('COUNT', 'Id')` | `COUNT(Id)` |
| `libak_DynamicSOQLFunction(String functionName, String fieldName, String alias)` | `new libak_DynamicSOQLFunction('COUNT', 'Id', 'recordsCount')` | `COUNT(Id) recordsCount` |

### Methods

All methods are instance methods.

#### `fieldApiName()`

Returns the field API name used in the function.

- **Returns:** `String`

```apex
new libak_DynamicSOQLFunction('COUNT', 'Id', 'alias')
    .fieldApiName(); // Id
```

#### `stringify()`

Builds the SOQL function string, such as `COUNT(Id) recordsCount`.

- **Returns:** `String`

```apex
new libak_DynamicSOQLFunction('COUNT', 'Id', 'alias')
    .stringify(); // COUNT(Id) alias
```

## libak_DynamicSOQLConditionBlock

`public with sharing class`

Combines conditions and nested condition blocks with a logical operator. Nested blocks are stringified before the block's own conditions.

### Constructors

| Constructor | Description |
|---|---|
| `libak_DynamicSOQLConditionBlock(String operator)` | Creates an empty block. `operator` is `AND` or `OR`. |

```apex
libak_DynamicSOQLConditionBlock conditionBlock = new libak_DynamicSOQLConditionBlock('AND');
```

### Methods

All methods are instance methods. The examples use `FieldPathConstructor` from demo-app:

```apex
FieldPathConstructor fpc = new FieldPathConstructor();
```

#### `addCondition(libak_DynamicSOQLCondition condition)`

Adds a condition to the current block.

| Parameter | Type | Description |
|---|---|---|
| `condition` | [`libak_DynamicSOQLCondition`](#libak_dynamicsoqlcondition) | The condition to add. |

- **Returns:** `libak_DynamicSOQLConditionBlock` (the current block)

```apex
libak_DynamicSOQLConditionBlock conditionBlock = new libak_DynamicSOQLConditionBlock('OR')
    .addCondition(new libak_DynamicSOQLCondition('Name', '=', 'Test_1'));

System.debug(conditionBlock.stringify('Account', fpc)); // (Name = 'Test_1')

conditionBlock.addCondition(new libak_DynamicSOQLCondition('Name', '=', 'Test_2'));
System.debug(conditionBlock.stringify('Account', fpc)); // (Name = 'Test_1' OR Name = 'Test_2')
```

#### `addConditionBlock(libak_DynamicSOQLConditionBlock conditionBlock)`

Adds a nested condition block to the current one, so you can build conditions like `(condition OR condition) AND condition`.

| Parameter | Type | Description |
|---|---|---|
| `conditionBlock` | `libak_DynamicSOQLConditionBlock` | The block to nest. |

- **Returns:** `libak_DynamicSOQLConditionBlock` (the current block)

```apex
libak_DynamicSOQLConditionBlock conditionBlock = new libak_DynamicSOQLConditionBlock('AND')
    .addCondition(new libak_DynamicSOQLCondition('Name', '=', 'Test1'))
    .addConditionBlock(
        new libak_DynamicSOQLConditionBlock('OR')
        .addCondition(new libak_DynamicSOQLCondition('Phone', '=', '12345'))
        .addCondition(new libak_DynamicSOQLCondition('Phone', '=', '123456'))
    );

System.debug(conditionBlock.stringify('Account', fpc)); // ((Phone = '12345' OR Phone = '123456') AND Name = 'Test1')
```

#### `switchOperator(String operator)`

Changes the logical operator.

| Parameter | Type | Description |
|---|---|---|
| `operator` | `String` | `AND` or `OR`. |

- **Returns:** `libak_DynamicSOQLConditionBlock` (the current block)

```apex
libak_DynamicSOQLConditionBlock conditionBlock = new libak_DynamicSOQLConditionBlock('AND')
    .addCondition(new libak_DynamicSOQLCondition('Phone', '=', '12345'))
    .addCondition(new libak_DynamicSOQLCondition('Phone', '=', '123456'));

System.debug(conditionBlock.stringify('Account', fpc)); // (Phone = '12345' AND Phone = '123456')
conditionBlock.switchOperator('OR');
System.debug(conditionBlock.stringify('Account', fpc)); // (Phone = '12345' OR Phone = '123456')
```

#### `fieldsApiNames()`

Returns the field API names from all conditions in this block and its nested blocks.

- **Returns:** `Set<String>`
- **Throws:** `libak_DynamicSOQLCondition.DynamicSOQLConditionException` if a condition has neither a field name nor a function.

```apex
libak_DynamicSOQLConditionBlock conditionBlock = new libak_DynamicSOQLConditionBlock('AND')
    .addCondition(new libak_DynamicSOQLCondition('Phone', '=', '121345'))
    .addCondition(new libak_DynamicSOQLCondition('FirstName', '=', 'Test'))
    .addCondition(new libak_DynamicSOQLCondition('LastName', '=', 'Test'));

conditionBlock.fieldsApiNames(); // {'Phone', 'FirstName', 'LastName'}
```

#### `stringify(String sobjectApiName, libak_DynamicSOQL.ISobjectFieldPathConstructable fieldPathConstructor)`

Builds the condition block string for a `WHERE` or `HAVING` clause.

| Parameter | Type | Description |
|---|---|---|
| `sobjectApiName` | `String` | API name of the sObject the conditions apply to. |
| `fieldPathConstructor` | `libak_DynamicSOQL.ISobjectFieldPathConstructable` | Resolves the field in each condition. |

- **Returns:** `String`
- **Throws:** `libak_DynamicSOQLConditionBlock.DynamicSOQLConditionBlockException` if the operator isn't `AND` or `OR`.

## libak_DynamicSOQLCondition

`public with sharing class`

Represents one condition in the form `<FieldName> <operator> <value>`.

### Constructors

| Constructor | Description |
|---|---|
| `libak_DynamicSOQLCondition(String fieldName, String operator, Object value)` | Any value; it is converted with `String.valueOf`. |
| `libak_DynamicSOQLCondition(libak_DynamicSOQLFunction function, String operator, Object value)` | A function on the left side, for `HAVING` clauses. |
| `libak_DynamicSOQLCondition(String fieldName, String operator, Datetime value)` | Formatted in GMT as `yyyy-MM-ddTHH:mm:ssZ`. |
| `libak_DynamicSOQLCondition(String fieldName, String operator, Date value)` | Formatted as `yyyy-MM-dd`. |
| `libak_DynamicSOQLCondition(String fieldName, String operator, String value)` | Quoted for text fields. `null` becomes `null`. |
| `libak_DynamicSOQLCondition(String fieldName, String operator, List<String> values)` | A list of values for `IN`, `NOT IN`, `INCLUDES`, and `EXCLUDES`. |
| `libak_DynamicSOQLCondition(String fieldName, String operator, libak_DynamicSOQL soqlValue)` | A semi-join subquery, such as `AccountId IN (SELECT Id FROM Account)`. |

```apex
libak_DynamicSOQLCondition booleanCondition = new libak_DynamicSOQLCondition('IsDeleted', '=', false);
libak_DynamicSOQLCondition numberCondition = new libak_DynamicSOQLCondition('Amount', '>=', 100);

libak_DynamicSOQLCondition functionCondition = new libak_DynamicSOQLCondition(
    new libak_DynamicSOQLFunction('COUNT', 'Id'),
    '>',
    100
);

libak_DynamicSOQLCondition datetimeCondition = new libak_DynamicSOQLCondition('CreatedDate', '>', Datetime.newInstance(2022, 01, 01, 01, 01, 01));
libak_DynamicSOQLCondition dateCondition = new libak_DynamicSOQLCondition('Birthdate', '>', Date.newInstance(2022, 01, 01));
libak_DynamicSOQLCondition stringCondition = new libak_DynamicSOQLCondition('Name', '=', 'It\'s a string');

libak_DynamicSOQLCondition listCondition = new libak_DynamicSOQLCondition('Name', 'IN', new List<String>{'Name 1', 'Name 2'});
// Name IN ('Name 1','Name 2')
// Interests__c is a multi-select picklist field
libak_DynamicSOQLCondition includesCondition = new libak_DynamicSOQLCondition('Interests__c', 'INCLUDES', new List<String>{'value1', 'value2'});
// Interests__c INCLUDES (value1;value2)

libak_DynamicSOQLCondition soqlCondition = new libak_DynamicSOQLCondition('AccountId', 'IN',
    Soql.factory.build(Account.SObjectType)
    .withField('Id')
    .withConditions(
        new libak_DynamicSOQLConditionBlock('AND')
        .addCondition(new libak_DynamicSOQLCondition('Industry', '=', 'Government'))
    )
);
// AccountId IN (SELECT Id FROM Account WHERE (Industry = 'Government'))
```

#### Bind variables

Add `:` to the operator to use a bind variable. The value is the variable name and isn't quoted:

```apex
Set<Id> someVariable = new Set<Id>{ /* record IDs */ };
libak_DynamicSOQLCondition variableCondition = new libak_DynamicSOQLCondition('Id', 'IN:', 'someVariable');
// Id IN: someVariable
```

> [!NOTE]
> The variable must be in scope where you call `Database.query`.

#### Supported operators

`=`, `!=`, `<`, `<=`, `>`, `>=`, `LIKE`, `IN`, `NOT IN`, `INCLUDES`, `EXCLUDES`, each optionally followed by `:` for a bind variable.

### Methods

All methods are instance methods.

#### `fieldApiName()`

Returns the field API name used in the condition, or the function's field if the condition uses a function.

- **Returns:** `String`
- **Throws:** `libak_DynamicSOQLCondition.DynamicSOQLConditionException` if the condition has neither a field name nor a function.

#### `stringify(String sobjectApiName, libak_DynamicSOQL.ISobjectFieldPathConstructable fieldPathConstructor)`

Builds the condition string, such as `Name = 'Andrew'`.

| Parameter | Type | Description |
|---|---|---|
| `sobjectApiName` | `String` | API name of the sObject the condition applies to. |
| `fieldPathConstructor` | `libak_DynamicSOQL.ISobjectFieldPathConstructable` | Resolves the field to choose how to format the value. |

- **Returns:** `String`
- **Throws:** `libak_DynamicSOQLCondition.DynamicSOQLConditionException` if the operator isn't [supported](#supported-operators).

## libak_DynamicSOQLOrderBy

`public with sharing class`

Represents an `ORDER BY` clause.

### Constructors

| Constructor | Description |
|---|---|
| `libak_DynamicSOQLOrderBy(List<String> orderByFields)` | Ascending, nulls last. |
| `libak_DynamicSOQLOrderBy(List<String> orderByFields, Boolean isDESC)` | Descending if `isDESC` is `true`; nulls last. |
| `libak_DynamicSOQLOrderBy(List<String> orderByFields, Boolean isDESC, Boolean isNullsFirst)` | Nulls first if `isNullsFirst` is `true`. |

```apex
libak_DynamicSOQLOrderBy orderBy = new libak_DynamicSOQLOrderBy(new List<String>{'Name', 'Id'});
// ORDER BY Name,Id ASC NULLS LAST
libak_DynamicSOQLOrderBy orderByDesc = new libak_DynamicSOQLOrderBy(new List<String>{'Name', 'Id'}, true);
// ORDER BY Name,Id DESC NULLS LAST
libak_DynamicSOQLOrderBy orderByDescNullsFirst = new libak_DynamicSOQLOrderBy(new List<String>{'Name', 'Id'}, true, true);
// ORDER BY Name,Id DESC NULLS FIRST
```

### Methods

All methods are instance methods.

#### `fieldsApiNames()`

Returns a copy of the fields used in the `ORDER BY` clause.

- **Returns:** `List<String>`

#### `stringify()`

Builds the `ORDER BY` clause, such as `ORDER BY Name ASC NULLS LAST`.

- **Returns:** `String`

## libak_DynamicSOQLGroupBy

`public with sharing class`

Represents a `GROUP BY` clause, used to build aggregate queries.

### Constructors

| Constructor | Description |
|---|---|
| `libak_DynamicSOQLGroupBy(List<String> fieldGroupByList)` | Groups by the given fields. |

```apex
libak_DynamicSOQLGroupBy groupBy = new libak_DynamicSOQLGroupBy(new List<String>{'StageName'});
```

### Methods

All methods are instance methods.

#### `fieldsApiNames()`

Returns a copy of the fields used in the `GROUP BY` clause.

- **Returns:** `List<String>`

#### `withHaving(libak_DynamicSOQLConditionBlock conditionBlock)`

Adds a `HAVING` clause to the `GROUP BY` clause.

| Parameter | Type | Description |
|---|---|---|
| `conditionBlock` | [`libak_DynamicSOQLConditionBlock`](#libak_dynamicsoqlconditionblock) | The `HAVING` conditions. |

- **Returns:** `libak_DynamicSOQLGroupBy`

```apex
libak_DynamicSOQLGroupBy groupBy = new libak_DynamicSOQLGroupBy(new List<String>{'Name'})
    .withHaving(
        new libak_DynamicSOQLConditionBlock('AND')
        .addCondition(new libak_DynamicSOQLCondition(new libak_DynamicSOQLFunction('COUNT', 'Name'), '>', 10))
    );
// GROUP BY Name HAVING (COUNT(Name) > 10)
```

#### `stringify(String sobjectApiName, libak_DynamicSOQL.ISobjectFieldPathConstructable fieldPathConstructor)`

Builds the `GROUP BY` part of the SOQL string.

| Parameter | Type | Description |
|---|---|---|
| `sobjectApiName` | `String` | API name of the sObject being grouped. |
| `fieldPathConstructor` | `libak_DynamicSOQL.ISobjectFieldPathConstructable` | Used to stringify the `HAVING` conditions. |

- **Returns:** `String`

## Exceptions

| Exception | Thrown when |
|---|---|
| `libak_DynamicSOQL.DynamicSOQLException` | `stringify()`: the sObject doesn't exist, or a subquery's relationship name isn't a child relationship of the parent sObject. |
| `libak_DynamicSOQLCondition.DynamicSOQLConditionException` | `stringify()`: the comparison operator isn't supported. `fieldApiName()`: the condition has neither a field name nor a function. |
| `libak_DynamicSOQLConditionBlock.DynamicSOQLConditionBlockException` | `stringify()`: the block operator isn't `AND` or `OR`. |

Error messages come from the custom labels `NoSObject`, `NoChildSObject`, `WrongComparisonOperator`, and `NoFieldApiNameInSOQLCondition`.
