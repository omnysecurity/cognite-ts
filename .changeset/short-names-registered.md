---
'@omnysecurity/cognite-helpers': minor
---

Make a view added with `registerView` known by its short names

- `registerView` now registers a view under its `externalId` and `space__externalId`, as `createHelpers` does for the views it is given. It used to register the full id only.
- `isKnownView('MyView')` is now true for a registered view, and `getView('MyView')` returns it.
