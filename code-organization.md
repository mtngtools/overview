# Code Organization

Dependency management is hard. In order for each reference solution to minimize dependencies, components are broken down into smaller, more manageable pieces.

Ultimately the packages will be groups into multiple monorepos, but initially a single monorepo will be used for most packages.

## UTILS

Domain-agnostic technical libraries and helpers. External dependencies limited to types and interfaces.

| Package | Description |
| :--- | :--- |
| `utils-core` | Core utility functions shared across packages. |
| `utils-hls-types`¹ | Core types and interfaces for HLS utilities. |
| `utils-hls-parser`¹ | HLS manifest parser for main and variant manifests. |
| `utils-hls-core`¹ | HLS pipeline orchestration and interfaces. |
| `utils-unstorage` | Storage drivers and utilities based on unstorage. |
| `utils-date` | Dependency-free utilities for date manipulation. |

## CORE

Pure business logic, types, and interfaces specific to the mtngTOOLS domain. Can depend on: `UTILS`.

| Package | Description |
| :--- | :--- |
| `core-types` | TypeScript definitions and interfaces. |
| `core` | Main core library. |
| `core-plus` | Extended core functionality. |

## FRAME

Framework-specific libraries. Can depend on: `UTILS` and `CORE`.

| Package | Description |
| :--- | :--- |
| `frame-vue` | Vue.js component and composable library. |
| `frame-vue-mux` | Mux Vue.js component and composable library. |
| `frame-vue-admin` | Vue.js admin component and composable library. |
| `frame-h3` | h3 event handler library. |
| `frame-h3-admin` | h3 admin event handler library. |
| `frame-nuxt` | Nuxt.js module and layer library. |
| `frame-nuxt-admin` | Nuxt.js admin module and layer library. |
| `frame-date` | Advanced date utilities wrapping date library (Luxon). |
| `frame-hls-base`¹ | Default HLS client implementation (Core + Transfer). |
| `frame-hls-cli`¹ | Basic CLI for HLS transfer (no custom transfer options). |
| `frame-hls-transfer`¹ | HLS transfer implementations (fetch, storage). |

## PROVIDE

Utilities and implementations of core interfaces for specific deployment providers. Can depend on: `UTILS` and `CORE`.

| Package | Description |
| :--- | :--- |
| `provide-aws` | AWS implementation of core interfaces. |
| `provide-aws-unstorage` | AWS specific storage drivers. |
| `provide-mux` | Mux video platform integration. |

## COMPOSE

Working reference solutions and concrete implementations. Can depend on: `UTILS`, `CORE`, `FRAME`, and `PROVIDE`.

| Repository | Description |
| :--- | :--- |
| `compose-ref-attend-aws-nuxt-mux` | Reference attendee site for AWS + Nuxt + Mux. |
| `compose-ref-admin-aws-nuxt-mux` | Reference admin site for AWS + Nuxt + Mux. |
| `compose-ref-api-aws-nuxt-mux` | Reference integration for AWS + Nuxt (Nitro) + Mux. |

## BUILD (future)

Infrastructure shell. Once packages are split from the initial mono-repo, build repositories will provide the pnpm workspace and turbo build configuration. 

| Repository | Description |
| :--- | :--- |
| `build` | Gitmodules, pnpm workspace, turbo build config. |

[^1]: These packages live in the **hls** repository, not the main monorepo.
