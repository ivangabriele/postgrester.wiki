# Deprecations

All deprecations listed here will be removed in the next major version release.

## `baseUri` option

- From: `v1.1.0`
- Planned: `v2.0.0`

Replace:

```js
const postgrestClient = postgrester.create({
  baseUri: "https://api.example.com"
});
```

by:

```js
const postgrestClient = postgrester.create({
  axiosConfig: { baseURL: "https://api.example.com" }
});
```