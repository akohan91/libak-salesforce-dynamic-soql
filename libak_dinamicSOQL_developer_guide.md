<div align="center">

# Libak Dynamic SOQL: Developer Guide

[← Back to README](README.md) · [Apex API Reference](libak_DynamicSOQL.md) · [JavaScript API Reference](libak_DynamicSOQL_JS_API.md)

</div>

---

## Table of Contents

- [Introduction](#introduction)
- [Step 1: Implement a Field Path Constructor](#step-1-implement-a-field-path-constructor)
- [Step 2: Create the Factory](#step-2-create-the-factory)
- [Step 3: Build a Query](#step-3-build-a-query)
- [Step 4: Run the Query](#step-4-run-the-query)
- [Examples](#examples)
- [Advanced Topics](#advanced-topics)

## Introduction

Libak Dynamic SOQL is a utility library that simplifies creating and working with dynamic SOQL queries in Salesforce. It provides a fluent, object-oriented interface for constructing complex SOQL queries programmatically, which reduces the risk of runtime errors and improves code readability.

## Step 1: Implement a Field Path Constructor

To build `WHERE` and `HAVING` clauses, the library needs to know the type of each field in a condition (for example, to decide whether a value needs quotes). It gets this information from an implementation of `libak_DynamicSOQL.ISobjectFieldPathConstructable` that you provide.

The [demo-app](demo-app/main/default/classes) folder contains a ready-to-use implementation:

```apex
public with sharing class FieldPathConstructor implements libak_DynamicSOQL.ISobjectFieldPathConstructable {
    public libak_DynamicSOQL.ISobjectFieldPath construct(String sobjectApiName, String fieldPath) {
        return new SobjectFieldPath(sobjectApiName, fieldPath);
    }
}
```

[`SobjectFieldPath`](demo-app/main/default/classes/SobjectFieldPath.cls) implements `libak_DynamicSOQL.ISobjectFieldPath`. It resolves relationship paths such as `Account.Name` or `Owner.Profile.Name` and throws an exception if an object or field doesn't exist.

## Step 2: Create the Factory

The library uses a factory pattern to create SOQL builders. Initialize the factory once with your field path constructor, for example in a utility class:

```apex
public with sharing class Soql {
    public static libak_DynamicSOQL.Factory factory = new libak_DynamicSOQL.Factory(
        new FieldPathConstructor()
    );
}
```

Every query built by `Soql.factory` (and every subquery added to it) uses this field path constructor.

## Step 3: Build a Query

### Query Builder

Use the factory to build SOQL queries step by step:

```apex
String soqlString = Soql.factory.build(Account.SObjectType)
    .withField('Id')
    .withField('Name')
    .withConditions(
        new libak_DynamicSOQLConditionBlock('AND')
        .addCondition(new libak_DynamicSOQLCondition('Name', 'LIKE', '%Inc%'))
    )
    .withOrderBy(new libak_DynamicSOQLOrderBy(new List<String>{'Name'}))
    .stringify();
```

### Condition Builder

For complex `WHERE` clauses, use condition blocks:

```apex
libak_DynamicSOQLConditionBlock conditions = new libak_DynamicSOQLConditionBlock('AND')
    .addCondition(new libak_DynamicSOQLCondition('CreatedDate', '>=', Datetime.now().addDays(-7)))
    .addCondition(new libak_DynamicSOQLCondition('AnnualRevenue', '>', 1000000));

String soqlString = Soql.factory.build(Account.SObjectType)
    .withField('Id')
    .withField('Name')
    .withConditions(conditions)
    .stringify();
```

## Step 4: Run the Query

`stringify()` returns a plain SOQL string, so run it with `Database.query`:

```apex
List<Account> accounts = Database.query(soqlString);
```

**Try it:** deploy `demo-app` and run this in Anonymous Apex:

```apex
System.debug(DynamicSOQLUsage.buildSoqlString());
System.debug(JSON.serializePretty(Database.query(DynamicSOQLUsage.buildSoqlString())));
System.debug(DynamicSOQLUsage.buildAggregateSoqlString());
System.debug(JSON.serializePretty(Database.query(DynamicSOQLUsage.buildAggregateSoqlString())));
```

## Examples

### Basic Query

```apex
String soqlString = Soql.factory.build(Account.SObjectType)
    .withField('Id')
    .withField('Name')
    .withField('Phone')
    .withConditions(
        new libak_DynamicSOQLConditionBlock('AND')
        .addCondition(new libak_DynamicSOQLCondition('Name', 'LIKE', '%Inc%'))
    )
    .stringify();

List<Account> accounts = Database.query(soqlString);
```

### Relationship Queries

```apex
String soqlString = Soql.factory.build(Contact.SObjectType)
    .withField('Id')
    .withField('FirstName')
    .withField('LastName')
    .withField('Email')
    .withField('Account.Name')
    .withField('Account.Industry')
    .withConditions(
        new libak_DynamicSOQLConditionBlock('AND')
        .addCondition(new libak_DynamicSOQLCondition('Account.Industry', '=', 'Technology'))
    )
    .stringify();

List<Contact> contacts = Database.query(soqlString);
```

### Subqueries

```apex
String soqlString = Soql.factory.build(Account.SObjectType)
    .withField('Id')
    .withField('Name')
    .withSubQuery(
        'Contacts',
        Soql.factory.build(Contact.SObjectType)
        .withField('FirstName')
        .withField('Email')
        .withConditions(
            new libak_DynamicSOQLConditionBlock('AND')
            .addCondition(new libak_DynamicSOQLCondition('Email', '!=', (String)null))
        )
    )
    .stringify();

List<Account> accountsWithContacts = Database.query(soqlString);
```

> [!NOTE]
> The first argument of `withSubQuery` is the child **relationship name** (`Contacts`), not the object name. `stringify()` throws `libak_DynamicSOQL.DynamicSOQLException` if the parent object has no such relationship.

### Aggregate Queries

```apex
String soqlString = Soql.factory.build(Opportunity.SObjectType)
    .withField('StageName')
    .withFunction(new libak_DynamicSOQLFunction('SUM', 'Amount', 'amount'))
    .withFunction(new libak_DynamicSOQLFunction('COUNT', 'Id', 'oppCount'))
    .withGroupBy(
        new libak_DynamicSOQLGroupBy(new List<String>{'StageName'})
        .withHaving(
            new libak_DynamicSOQLConditionBlock('AND')
            .addCondition(new libak_DynamicSOQLCondition(
                new libak_DynamicSOQLFunction('SUM','Amount'), '>', 10000)
            )
        )
    )
    .stringify();

List<AggregateResult> results = Database.query(soqlString);
```

## Advanced Topics

### Dynamic Field Selection

```apex
List<String> fieldsToQuery = new List<String>();
Map<String, Schema.SObjectField> fieldMap = Schema.SObjectType.Account.fields.getMap();

for (String fieldName : fieldMap.keySet()) {
    Schema.DescribeFieldResult describe = fieldMap.get(fieldName).getDescribe();
    if (describe.isAccessible()) {
        fieldsToQuery.add(fieldName);
    }
}

libak_DynamicSOQL builder = Soql.factory.build(Account.SObjectType);
for (String field : fieldsToQuery) {
    builder.withField(field);
}

String soqlString = builder.stringify();
```

### Complex Nested Conditions

```apex
libak_DynamicSOQLConditionBlock mainCondition = new libak_DynamicSOQLConditionBlock('AND')
    .addCondition(new libak_DynamicSOQLCondition('Industry', '=', 'Technology'))
    .addConditionBlock(
        new libak_DynamicSOQLConditionBlock('OR')
        .addCondition(new libak_DynamicSOQLCondition('AnnualRevenue', '>', 1000000))
        .addCondition(new libak_DynamicSOQLCondition('NumberOfEmployees', '>', 500))
    );

String soqlString = Soql.factory.build(Account.SObjectType)
    .withField('Id')
    .withField('Name')
    .withConditions(mainCondition)
    .stringify();
```

### Field Path Management

Field paths are resolved by the `ISobjectFieldPathConstructable` you pass to the factory. The demo `SobjectFieldPath` class validates that the object, every relationship in the path, and the target field exist:

```apex
SobjectFieldPath path = new SobjectFieldPath('Account', 'Owner.Profile.Name');
Schema.DescribeFieldResult fieldDescribe = path.targetFieldDescribe();
```

### Building Queries in JavaScript

The [JavaScript API](libak_DynamicSOQL_JS_API.md) mirrors the Apex classes. Build the query in an LWC, send it to Apex as JSON, and turn it back into a `libak_DynamicSOQL` with `Soql.factory.build(String json)`. See [Send the Query to Apex](libak_DynamicSOQL_JS_API.md#send-the-query-to-apex).
