# Process Engine API

[![stable](https://img.shields.io/badge/lifecycle-STABLE-green.svg)](https://github.com/holisticon#open-source-lifecycle)
[![Development branches](https://github.com/bpm-crafters/process-engine-api/actions/workflows/development.yml/badge.svg)](https://github.com/bpm-crafters/process-engine-api/actions/workflows/development.yml)
[![Maven Central Version](https://img.shields.io/maven-central/v/dev.bpm-crafters.process-engine-api/process-engine-api)](https://central.sonatype.com/artifact/dev.bpm-crafters.process-engine-api/process-engine-api)

## Purpose of the library

This library provides a modern engine-agnostic API which can be used to implement process applications. By providing a set
of adapters to relevant process engines (Camunda Platform 7, Camunda Platform 8, Operaton, etc...) the library enforces separation of
the integration of process engine from the selection of the used engine. This approach fosters an easy migration between engines
and tries to achieve to support migrations with minimal (or even no) code modifications.

## 📚 Documentation

The documentation can be found [here](https://bpm-crafters.github.io/process-engine-api-docs/stable/) or in its
respective [repository](https://github.com/bpm-crafters/process-engine-api-docs).

## Provided API

The API consists of different parts independent of each other:

- Deployment API
- Evaluate Decision API
- Start Process API
- Correlate Message API
- Send Signal API
- Task Subscription API
- Service Task Completion API - see Process Engine Worker below
- User Task Completion API
- User Task Modification API
- Lifecycle Support
- User Task Support - a helpful component for simple user task management

## Process Engine API Testing

The process engine independent testing library, providing JGiven BDD Process tests:

- [Process Engine API Testing](https://github.com/bpm-crafters/process-engine-api-testing) [![Maven Central Version](https://img.shields.io/maven-central/v/dev.bpm-crafters.process-engine-api-testing/process-engine-api-testing-root)](https://maven-badges.herokuapp.com/maven-central/dev.bpm-crafters.process-engine-api-testing/process-engine-api-testing-root)

## Lifecycle Bridges

Process Engine provides Lifecycle Support for the following ecosystems:

- [Process Engine API Lifecycle Spring Boot](https://github.com/bpm-crafters/process-engine-api-lifecycle-springboot) [![Maven Central Version](https://img.shields.io/maven-central/v/dev.bpm-crafters.process-engine-api/process-engine-api-lifecycle-spring-boot)](https://central.sonatype.com/artifact/dev.bpm-crafters.process-engine-api/process-engine-api-lifecycle-spring-boot)

- [Process Engine API Lifecycle Quarkus](https://github.com/bpm-crafters/process-engine-api-lifecycle-quarkus) [![Maven Central Version](https://img.shields.io/maven-central/v/dev.bpm-crafters.process-engine-api/process-engine-api-lifecycle-quarkus)](https://central.sonatype.com/artifact/dev.bpm-crafters.process-engine-api/process-engine-api-lifecycle-quarkus)

## Available Engine Adapters

If you want to try the API, please refer to one of the adapter implementations matching your infrastructure. For example:

- [Camunda Platform 7 Adapter](https://github.com/bpm-crafters/process-engine-adapters-camunda-7) [![Maven Central Version](https://img.shields.io/maven-central/v/dev.bpm-crafters.process-engine-adapters/process-engine-adapter-camunda-platform-c7-root)](https://central.sonatype.com/artifact/dev.bpm-crafters.process-engine-adapters/process-engine-adapter-camunda-platform-c7-root)

- [Camunda Platform 8 Adapter](https://github.com/bpm-crafters/process-engine-adapters-camunda-8) [![Maven Central Version](https://img.shields.io/maven-central/v/dev.bpm-crafters.process-engine-adapters/process-engine-adapter-camunda-platform-c8-root)](https://central.sonatype.com/artifact/dev.bpm-crafters.process-engine-adapters/process-engine-adapter-camunda-platform-c8-root)

- [CIB-Seven Adapter](https://github.com/bpm-crafters/process-engine-adapters-cib-seven) [![Maven Central Version](https://img.shields.io/maven-central/v/dev.bpm-crafters.process-engine-adapters/process-engine-adapter-cib-seven-root)](https://central.sonatype.org/artifact/dev.bpm-crafters.process-engine-adapters/process-engine-adapter-cib-seven-root)

- [Operaton Adapter](https://github.com/bpm-crafters/process-engine-adapters-operaton) [![Maven Central Version](https://img.shields.io/maven-central/v/dev.bpm-crafters.process-engine-adapters/process-engine-adapter-operaton-root)](https://central.sonatype.com/artifact/dev.bpm-crafters.process-engine-adapters/process-engine-adapter-operaton-root)

## Feature supported by adapters


|                                | C7 embedded | C7 remote | CIB7 | C8 | Operaton embedded | Operaton remote |
|--------------------------------|-------------|-----------|------|----|-------------------|-----------------|
| Deployment                     | ✅           | ✅         | ✅    | ✅  | ✅                 | ✅               |
| Decision Evaluation            | ✅           | ✅         | ❌    | ✅  | ✅                 | ✅               |
| Start Process by definition    | ✅           | ✅         | ✅    | ✅  | ✅                 | ✅               |
| Start Process by definition at | ✅           | ✅         | ✅    | ✅  | ✅                 | ✅               |
| Start Process by message       | ✅           | ✅         | ✅    | ✅  | ✅                 | ✅               |
| Start Process by message at    | ✅           | ✅         | ✅    | ❌  | ✅                 | ✅               |
| Correlate message              | ✅           | ✅         | ✅    | ✅  | ✅                 | ✅               |
| Send signal                    | ✅           | ✅         | ✅    | ✅  | ✅                 | ✅               |
| Subscribe to task              | ✅           | ✅         | ✅    | ✅  | ✅                 | ✅               |
| Complete user task             | ✅           | ✅         | ✅    | ✅  | ✅                 | ✅               |
| Complete user task by error    | ✅           | ✅         | ✅    | ✅  | ✅                 | ✅               |
| Modify user task               | ✅           | ✅         | ✅    | ❌  | ✅                 | ✅               |
| Complete service task          | ✅           | ✅         | ✅    | ✅  | ✅                 | ✅               |
| Complete service task by error | ✅           | ✅         | ✅    | ✅  | ✅                 | ✅               |
| Fail service task              | ✅           | ✅         | ✅    | ✅  | ✅                 | ✅               |
| Lifecycle Support              | ✅           | ✅         | 🚧    | ✅  | 🚧                 | 🚧               |


*✅ supported · 🚧 in development · ❌ not supported*

## Process Engine Worker

If you are using the Process Engine API to provide external task workers using Spring Boot, there is a library with improved support for it:

- [Process Engine Worker](https://github.com/bpm-crafters/process-engine-worker) [![Maven Central Version](https://img.shields.io/maven-central/v/dev.bpm-crafters.process-engine-worker/process-engine-worker-root)
  ](https://central.sonatype.com/artifact/dev.bpm-crafters.process-engine-worker/process-engine-worker-root)

## 📚 Documentation

The API documentation can be found [here](https://bpm-crafters.github.io/process-engine-api-docs/stable/) or in its
respective [repository](https://github.com/bpm-crafters/process-engine-api-docs).

## Anatomy

The library contains of the following Maven modules:

- `process-engine-api`: pure API written in Kotlin (100% Java-compatible)
- `process-engine-api-impl`: commons implementation, which is independent of the selected engine and can be used for adapter implementations.

## Contribution and Development

If you are missing a feature or found a bug, please [open an issue](https://github.com/bpm-crafters/process-engine-api/issues)
on this project and provide a pull request. If you have general questions, make sure to stop by
our [discussions](https://github.com/orgs/bpm-crafters/discussions).
