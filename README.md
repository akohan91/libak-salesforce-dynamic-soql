<div align="center">

<img src="assets/small_logo.png" alt="Salesforce Dynamic SOQL logo" height="64">

# Salesforce Dynamic SOQL

**Build dynamic, injection-safe SOQL queries in Apex and JavaScript with a fluent, object-oriented API.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Language: Apex](https://img.shields.io/badge/Language-Apex-00A1E0?logo=salesforce&logoColor=white)](force-app/main/default/classes)
[![Language: JavaScript](https://img.shields.io/badge/Language-JavaScript-F7DF1E?logo=javascript&logoColor=black)](force-app/main/default/lwc/soql)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-akohan-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/akohan)

[Developer Guide](libak_dinamicSOQL_developer_guide.md) · [Apex API Reference](libak_DynamicSOQL.md) · [JavaScript API Reference](libak_DynamicSOQL_JS_API.md) · [Report an Issue](https://github.com/akohan91/libak-salesforce-dynamic-soql/issues)

</div>

---

## Table of Contents

- [Salesforce Dynamic SOQL](#salesforce-dynamic-soql)
  - [Table of Contents](#table-of-contents)
  - [Overview](#overview)
  - [Features](#features)
  - [Quick Example](#quick-example)
  - [Architecture](#architecture)
  - [Getting Started](#getting-started)
    - [Prerequisites](#prerequisites)
    - [Installation](#installation)
    - [Project Structure](#project-structure)
  - [Documentation](#documentation)
  - [Contributing](#contributing)
  - [License](#license)
  - [Contact](#contact)

## Overview

**Salesforce Dynamic SOQL** is an open-source library that helps Salesforce developers write dynamic and efficient SOQL (Salesforce Object Query Language) queries in both Apex and JavaScript, improving productivity and code maintainability.

Instead of concatenating strings, you describe a query with objects (fields, conditions, functions, `GROUP BY`, `ORDER BY`) and let the library build a valid, escaped SOQL string.

## Features

| | Feature | Description |
|---|---|---|
| 🧱 | **Dynamic query generation** | Build SOQL queries programmatically: fields, functions, subqueries, `WHERE`, `GROUP BY` / `HAVING`, `ORDER BY`, `LIMIT`, `OFFSET`. |
| 🔁 | **Apex and JavaScript** | The JavaScript API mirrors the Apex one, so you can build a query in an LWC, send it as JSON, and run it in Apex. |
| 🛡️ | **Safe and secure** | Values are escaped with `String.escapeSingleQuotes`, and bind variables are supported (`=:`, `IN:`) to help prevent SOQL injection. |
| 🔍 | **FLS helper** | `infoToFLSCheck()` returns every object and field a query touches, ready for a field-level security check. |
| 🧩 | **Customizable** | Plug in your own field-path resolver through the `ISobjectFieldPathConstructable` interface. |

## Quick Example

```apex
String soqlString = Soql.factory.build(Account.SObjectType)
    .withField('Id')
    .withField('Name')
    .withField('Owner.Name')
    .withConditions(
        new libak_DynamicSOQLConditionBlock('AND')
        .addCondition(new libak_DynamicSOQLCondition('Name', 'LIKE', '%Oil%'))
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
    )
    .stringify();

List<Account> accounts = Database.query(soqlString);
```

> [!TIP]
> `Soql.factory` is a small helper class from [demo-app](demo-app/main/default/classes/Soql.cls). See [Step 2 of the Developer Guide](libak_dinamicSOQL_developer_guide.md#step-2-create-the-factory) to set it up.

## Architecture

```mermaid
classDiagram
    direction LR
    class libak_DynamicSOQL {
        +withField(String)
        +withFunction(libak_DynamicSOQLFunction)
        +withSubQuery(String, libak_DynamicSOQL)
        +withConditions(libak_DynamicSOQLConditionBlock)
        +withGroupBy(libak_DynamicSOQLGroupBy)
        +withOrderBy(libak_DynamicSOQLOrderBy)
        +withLimit(Integer)
        +withOffset(Integer)
        +infoToFLSCheck()
        +stringify() String
    }
    class Factory {
        +build(SObjectType)
        +build(String json)
    }
    class ISobjectFieldPathConstructable {
        <<interface>>
        +construct(String, String) ISobjectFieldPath
    }
    Factory ..> libak_DynamicSOQL : builds
    Factory --> ISobjectFieldPathConstructable
    libak_DynamicSOQL --> libak_DynamicSOQLFunction
    libak_DynamicSOQL --> libak_DynamicSOQLConditionBlock
    libak_DynamicSOQL --> libak_DynamicSOQLGroupBy
    libak_DynamicSOQL --> libak_DynamicSOQLOrderBy
    libak_DynamicSOQLConditionBlock --> libak_DynamicSOQLCondition
    libak_DynamicSOQLGroupBy --> libak_DynamicSOQLConditionBlock : HAVING
    libak_DynamicSOQLCondition --> libak_DynamicSOQLFunction
```

The field-path constructor resolves field paths such as `Account.Name` to a `DescribeFieldResult`, so conditions can format values correctly for each field type.

## Getting Started

### Prerequisites

- A Salesforce org (Developer Edition, sandbox, or scratch org).
- [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli) if you deploy from source.

### Installation

**Option 1: Salesforce CLI**

```bash
git clone https://github.com/akohan91/libak-salesforce-dynamic-soql.git
cd libak-salesforce-dynamic-soql
sf project deploy start --source-dir force-app --target-org <your-org-alias>
```

To also deploy the example `ISobjectFieldPathConstructable` implementation and the `Soql` factory helper, deploy `demo-app` too:

```bash
sf project deploy start --source-dir demo-app --target-org <your-org-alias>
```

**Option 2: Deploy button**

<a href="https://githubsfdeploy.herokuapp.com?owner=akohan91&repo=libak-salesforce-dynamic-soql&ref=main">
  <img alt="Deploy to Salesforce" src="https://raw.githubusercontent.com/afawcett/githubsfdeploy/master/deploy.png">
</a>

You can also deploy the source with any other tool you prefer (Workbench, an IDE, and so on).

> [!NOTE]
> Building `WHERE` and `HAVING` clauses requires an `ISobjectFieldPathConstructable` implementation. The library doesn't ship one; use the one in `demo-app` or write your own.

### Project Structure

```text
force-app/main/default/
├── classes/            # Apex library: libak_DynamicSOQL* classes
│   └── tests/          # Apex unit tests
├── labels/             # Custom labels used in error messages
└── lwc/soql/           # JavaScript API (LWC module "c/soql")
demo-app/main/default/classes/
├── FieldPathConstructor.cls  # ISobjectFieldPathConstructable implementation
├── SobjectFieldPath.cls      # ISobjectFieldPath implementation
├── Soql.cls                  # Shared libak_DynamicSOQL.Factory
└── DynamicSOQLUsage.cls      # Usage examples
```

## Documentation

| Document | Description |
|---|---|
| 📘 [Developer Guide](libak_dinamicSOQL_developer_guide.md) | Step-by-step setup and usage examples. |
| 📗 [Apex API Reference](libak_DynamicSOQL.md) | Every Apex class, constructor, and method. |
| 📙 [JavaScript API Reference](libak_DynamicSOQL_JS_API.md) | The JavaScript mirror for building queries in LWC. |

## Contributing

Contributions are welcome! Here's how to get started:

1. **🍴 Fork the repository.**
2. **🌱 Create a new branch** for your changes, following the naming convention:

   | Type | Branch name |
   |---|---|
   | ✨ Feature | `feature/<branch-name>` |
   | 🐛 Bug fix | `bugfix/<branch-name>` |
   | 📚 Documentation | `doc/<branch-name>` |

3. **🔧 Make your changes and test them.** Make sure everything works.
4. **🚀 Push your branch** to your fork:

   ```bash
   git push origin <branch-name>
   ```

5. **📬 Open a pull request** to the `develop` branch with a clear description of your changes. PMD and deployment validation run automatically on pull requests to `develop`.

## License

This project is licensed under the [MIT License](LICENSE).

## Contact

If you have questions, feedback, or suggestions, feel free to reach out:

- 🐞 **GitHub Issues:** [Report an issue](https://github.com/akohan91/libak-salesforce-dynamic-soql/issues)
- 💼 **LinkedIn:** [akohan](https://www.linkedin.com/in/akohan)
- ✉️ **Email:** akohan91@gmail.com

Thank you for using Salesforce Dynamic SOQL! We hope this library makes your development process more efficient and enjoyable. 🚀
