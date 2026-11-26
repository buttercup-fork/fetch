# Fetch changelog

## v0.4.0
_2026-11-26_ (CodeKunde fork)

 * **Breaking:** requires NodeJS 22+ (18 and 20 are end of life); CI covers 22 and 24
 * **New package name:** `@buttercup-fork/fetch` (import from it instead of `@buttercup/fetch`)
 * Readme badge served from the repo instead of a dead CDN link
 * CI runs on branch pushes only, not tags
 * Repository, install command and test badge point to `github.com/buttercup-fork/fetch`
 * Published on npm as `@buttercup-fork/fetch`, staged from GitHub Actions through trusted publishing with provenance (`publish.yml`, started by hand); the package name `@buttercup/fetch` stays upstream's

## v0.3.0
_2026-09-26_ (CodeKunde fork)

 * **Breaking:** requires NodeJS 18+. NodeJS now uses its built-in `fetch`, like browsers, web workers and React Native already did, so `node-fetch` (and its deprecated `node-domexception`) is no longer a dependency
 * Single entry for all platforms; no build step
 * `fetch` looks up the global `fetch` on each call, so a polyfill or test stub installed after import is used

## v0.2.1
_2023-09-12_

 * Expose `RequestInit` from browser entry
 * Expose `RequestInfo` from both entries

## v0.2.0
_2023-09-12_

 * Expose `RequestInit` interface in node types

## v0.1.2
_2023-07-18_

 * React-Native entry in `package.json`

## v0.1.1
_2023-04-24_

 * **Bugfix**:
   * #1 - Illegal invocation bug when using `fetch` in browsers

## v0.1.0
_2023-02-05_

 * Initial release
