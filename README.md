<img src="resource/image/logo-msh.png" alt="msh-test-contractor logo" width="200" />

# MSH (Micro-Service Helper)

<!-- toc -->

- [Idea](#idea)
- [Shared configuration](#shared-configuration)
- [List of tools](#list-of-tools)
  * [Work in progress](#work-in-progress)
- [Claude Code Skills](#claude-code-skills)
  * [implementing-msh](#implementing-msh)
  * [contract-testing-ts](#contract-testing-ts)
- [Project relations](#project-relations)

<!-- tocstop -->

## Idea

The idea behind MSH is a set of tools mimicking a framework in decoupling manner (Micro-Framework).

It is written to be used in Typescript/Node.js projects (and can also be used in web projects)

## Shared configuration

- [msh-config](https://github.com/beecode-rs/msh-config) ![npm](https://img.shields.io/npm/v/@beecode/msh-config) - eslint and prettier config shared between msh projects

## List of tools

- [msh-util](https://github.com/beecode-rs/msh-util) ![npm](https://img.shields.io/npm/v/@beecode/msh-util) - useful functions
- [msh-node-session](https://github.com/beecode-rs/msh-node-session) ![npm](https://img.shields.io/npm/v/@beecode/msh-node-session) - cls-hooked wrapper
- [msh-error](https://github.com/beecode-rs/msh-error) ![npm](https://img.shields.io/npm/v/@beecode/msh-error) - error collection
- [msh-logger](https://github.com/beecode-rs/msh-logger) ![npm](https://img.shields.io/npm/v/@beecode/msh-logger) - log abstraction
- [msh-env](https://github.com/beecode-rs/msh-env) ![npm](https://img.shields.io/npm/v/@beecode/msh-env) - env variable extraction with validation
- [msh-app-boot](https://github.com/beecode-rs/msh-app-boot) ![npm](https://img.shields.io/npm/v/@beecode/msh-app-boot) - app initialization abstraction, app creation/destruction flow control
- [msh-cli](https://github.com/beecode-rs/msh-cli) ![npm](https://img.shields.io/npm/v/@beecode/msh-cli) - helps with managing multi repo project

<details>
  <summary>Older versions</summary>

- [msh-node-app](https://github.com/beecode-rs/msh-node-app) ![npm](https://img.shields.io/npm/v/@beecode/msh-node-app)
- [msh-node-log](https://github.com/beecode-rs/msh-node-log) ![npm](https://img.shields.io/npm/v/@beecode/msh-node-log)
- [msh-node-error](https://github.com/beecode-rs/msh-node-error) ![npm](https://img.shields.io/npm/v/@beecode/msh-node-error)
- [msh-node-env](https://github.com/beecode-rs/msh-node-env) ![npm](https://img.shields.io/npm/v/@beecode/msh-node-env)
- [msh-node-util](https://github.com/beecode-rs/msh-node-util) ![npm](https://img.shields.io/npm/v/@beecode/msh-node-util)
- [msh-entity](https://github.com/beecode-rs/msh-entity) ![npm](https://img.shields.io/npm/v/@beecode/msh-entity) - in-memory entity cache. Use [React Query](https://tanstack.com/query) (frontend) or Redis (backend) instead.

</details>

### Work in progress

- [msh-orm](https://github.com/beecode-rs/msh-orm) ![npm](https://img.shields.io/npm/v/@beecode/msh-orm)
- [msh-test-contractor](https://github.com/beecode-rs/msh-test-contractor) ![npm](https://img.shields.io/npm/v/@beecode/msh-test-contractor) - using contracts to achieve integration test functionality by using only unit tests
- [msh-base-frame](https://github.com/beecode-rs/msh-base-frame) ![npm](https://img.shields.io/npm/v/@beecode/msh-base-frame) - simplify yeoman, used for setup and updating projects

## Claude Code Skills

MSH ships [Claude Code](https://claude.com/claude-code) skills that help you implement and test its packages.

### implementing-msh

The `implementing-msh` skill helps you implement features using the MSH packages (`msh-app-boot`, `msh-env`, `msh-error`, `msh-logger`, `msh-node-session`, `msh-util`, `msh-config`). Describe what you want to do and it routes you to the right package, checks your installed version against the version it knows, and writes code for your version. On a major-version mismatch it fetches the upstream README and migration notes so the code matches what you actually have installed. Install it into your project:

```bash
npx skills add beecode-rs/msh@implementing-msh
```

Once added, the skill is available in Claude Code when working in your repo, guiding package selection, version checks, and correct API usage for the packages above.

### contract-testing-ts

The `msh-test-contractor` package ships its own skill (`contract-testing-ts`) that helps you set up contract testing in a package and write `*.contract.yaml` files correctly. Install it from the test-contractor repo:

```bash
npx skills add beecode-rs/msh-test-contractor@contract-testing-ts
```

See the [msh-test-contractor README](packages/test-contractor/README.md#claude-code-skill) for details.

## Project relations
[![Project Relations](https://tinyurl.com/2ywn2zfg)](https://tinyurl.com/2ywn2zfg)<!--![Project Relations](./resource/diagram/project-relation.puml)-->
