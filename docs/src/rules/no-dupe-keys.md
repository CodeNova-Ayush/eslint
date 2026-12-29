---
title: no-dupe-keys
rule_type: problem
handled_by_typescript: true
---



When two data properties in an object literal have the same key, the second value overwrites the first. In the following example, `foo.bar` is `"qux"`.

```js
const foo = {
    bar: "baz",
    bar: "qux"
};
```

## Rule Details

This rule disallows duplicate keys in object literals. It checks computed keys when it can determine the property name, such as `["bar"]`.

A getter and a setter can share a key. Two getters or two setters with the same key are duplicates.

Examples of **incorrect** code for this rule:

::: incorrect

```js
/*eslint no-dupe-keys: "error"*/

const foo = {
    bar: "baz",
    bar: "qux"
};

const bar = {
    "bar": "baz",
    bar: "qux"
};

const baz = {
    0x1: "baz",
    1: "qux"
};

const computed = {
    bar: "baz",
    ["bar"]: "qux"
};

const duplicateGetters = {
    get value() { return 1; },
    get value() { return 2; }
};
```

:::

Examples of **correct** code for this rule:

::: correct

```js
/*eslint no-dupe-keys: "error"*/

const foo = {
    bar: "baz",
    quxx: "qux"
};

const counter = {
    count: 0,
    get value() { return this.count; },
    set value(n) { this.count = n; }
};

const obj = {
    "__proto__": baz, // defines object's prototype
    ["__proto__"]: qux // defines a property named "__proto__"
};
```

:::

## Options

This rule has no options.
