# Engineering Guide

## Purpose

This document describes how I prefer software to be designed, written, tested, and maintained. It is a practical reference for coding agents working with me on future projects.

The examples that informed this guide are mostly Go projects, but the principles are language- and framework-independent. Apply them equally to Java, Kotlin, Spring, Python, Node.js, NestJS, Angular, React, and other stacks. Translate the shape of the solution into the conventions of the chosen ecosystem instead of copying Go idioms literally.

This is a default direction, not a rigid rulebook. Existing project conventions and clear product requirements take precedence. When multiple choices are equally reasonable, prefer the one most consistent with this guide.

## Core Mindset

### Keep complexity controlled

Build the smallest structure that makes responsibilities clear and change safe. A small application may be simple and direct. A larger application should gain boundaries as its responsibilities grow. Do not introduce layers, patterns, or dependencies merely because they are fashionable.

Simple does not mean putting everything in one file. It means that the path from input to behavior to output is easy to follow.

### Make the system explicit

Prefer visible composition, direct calls, named dependencies, and ordinary control flow. A reader should be able to discover:

- where the application starts;
- how components are assembled;
- which component owns a behavior;
- what external systems are involved; and
- how failures travel through the system.

Avoid hidden lifecycle hooks, ambient state, reflection-heavy magic, and indirect framework behavior when an explicit alternative remains practical.

### Organize around responsibilities

Group code by what it does for the product, then separate responsibilities inside that area when useful. Keep related models, services, persistence, transport, and module wiring close enough that a feature can be understood locally.

Infrastructure shared by multiple features belongs in small, focused platform or shared packages. Do not turn a shared directory into a miscellaneous dumping ground.

### Separate policy from mechanism

Business and application decisions should not depend directly on filesystem access, subprocess execution, databases, network clients, UI frameworks, or serialization formats. Put replaceable mechanisms behind narrow boundaries when replacement, testing, or isolation provides real value.

Create boundaries at meaningful seams, not around every function.

### Prefer practical completeness

A feature is not only its main function. Consider configuration, errors, tests, documentation, packaging, deployment, and operational behavior in proportion to the project. Keep these concerns close to the code and automate recurring actions.

## How to Interpret These Rules

Use the following order when making a decision:

1. Satisfy the actual product requirement.
2. Follow established conventions in the current project.
3. Preserve consistency with adjacent code.
4. Apply the defaults in this guide.
5. Use ecosystem conventions where this guide is silent.

Ask before proceeding when a choice would materially change public behavior, data shape, architecture, security, dependencies, or operational cost. Make a reasonable local choice without asking when the decision is reversible and does not alter those boundaries.

## Project and Repository Structure

### Keep entry points thin

An executable entry point should parse startup input, assemble or request the application, invoke its lifecycle, and report terminal failures. It should not contain substantial business logic.

Typical entry-point responsibilities are:

- choose a command or runtime mode;
- load the application context;
- call setup, migration, routing, serving, or job methods;
- translate a final error into the platform's exit behavior.

Move reusable behavior behind a callable application boundary so it can be tested without starting the real process.

### Use a visible composition root

Construct major dependencies in one discoverable place. The composition root may be a module, application context, dependency-injection configuration, or framework bootstrap file. Regardless of technology, it should show the system's major pieces and their relationships.

Prefer constructor injection or explicit factory calls. Pass a dependency to the component that needs it. Avoid allowing business code to locate arbitrary dependencies through a global container.

It is acceptable for tiny tools to use a small configurable package-level dependency when this keeps the program simple and tests restore it safely. As the system grows, favor instance-level injection to avoid hidden coupling and concurrency problems.

### Favor feature cohesion

For a feature with meaningful behavior, a useful conceptual shape is:

- **model:** domain entities, value types, requests, responses, and filters;
- **service:** use cases, validation, orchestration, and domain decisions;
- **repository or gateway:** persistence and external data access;
- **controller, handler, or adapter:** transport-specific input and output;
- **module:** construction, exported capabilities, routes, and lifecycle hooks.

These are responsibilities, not mandatory filenames or layers. Combine them when the feature is small. Split them when a unit becomes hard to understand, test, or change independently.

In React or Angular, the same idea may become a feature folder containing components, state, API access, and tests. In Spring or NestJS, it may become a feature module containing controller, service, repository, and model code. In a Python CLI, it may be a command package with application logic and adapters.

### Distinguish internal and reusable code

Code that implements one application's features should remain application-private. Code intended to be reused across unrelated features should expose a small, stable API and have a clear name such as configuration, logging, auth, cache, database, API, or web.

Do not promote code to a shared area after a single use. Prefer a little local duplication over a premature abstraction that couples unrelated features.

### Keep files focused

A file should have one recognizable reason to change. Its name should accurately describe its contents. Split a file when it mixes responsibilities or becomes difficult to scan; do not split merely to meet an arbitrary line count.

Keep files that change together near each other. Favor shallow, unsurprising directory trees over deeply nested taxonomies.

## Modules, Interfaces, and Dependencies

### Design narrow interfaces

An interface should describe what a consumer needs, not everything an implementation can do. Keep it small and behavior-oriented. Introduce one when it creates a useful seam for testing, substitution, ownership, or isolation.

Good candidates include:

- storage adapters;
- command runners;
- format encoders and decoders;
- repositories;
- caches;
- authentication providers; and
- external service clients.

Do not create an interface solely to mirror every concrete class. Prefer concrete types for stable internal implementation details.

When a language supports it, include a compile-time or test-time assertion that an implementation satisfies its contract.

### Keep dependency direction clear

Transport code calls application or domain services. Services call repositories and external gateways through defined boundaries. Infrastructure implements those boundaries. Lower-level mechanisms should not know about controllers, pages, or commands.

Avoid cyclic dependencies. If two modules need each other, reconsider ownership or extract the small shared contract that actually connects them.

### Constructors should establish usable objects

A constructor or factory should return an object ready for its advertised use. It should initialize required state, accept required dependencies, and avoid leaving partially configured objects.

Keep constructor work predictable. Expensive I/O, long-running processes, and destructive actions should normally be explicit lifecycle calls rather than hidden construction side effects.

Use names such as `New`, `Create`, `Build`, or ecosystem equivalents consistently. Avoid multiple factories whose differences are unclear.

### Expose only intentional capabilities

Keep fields and functions private by default. Export or make public only what another module genuinely needs. A module may expose a repository or service intentionally when another feature depends on that capability, but its internal controller, logger, or implementation details should remain private.

## Functions and Control Flow

### Give each function one clear job

A function should operate at one level of abstraction. A controller binds input and delegates; a service coordinates a use case; a repository performs data access; a formatter transforms representation.

Extract helpers when they name a meaningful operation, remove repeated logic, or isolate complexity. Do not fragment straightforward code into tiny wrappers that add no meaning.

### Prefer direct calls

Call the dependency that owns the operation. Avoid chains of pass-through wrappers unless a layer adds validation, policy, translation, logging, caching, transaction control, or another visible responsibility.

Keep call sequences easy to read from top to bottom. A typical operation is:

1. obtain and validate input;
2. load required state;
3. apply the decision or transformation;
4. persist or invoke an external effect;
5. build and return the result.

### Use guard clauses and early returns

Handle invalid input and failures close to where they occur, then return. Keep the successful path visually clear and avoid deep nesting.

Prefer a sequence of explicit checks over a clever expression that combines unrelated failure cases. An `else` is useful when the branches are genuinely two sides of the same decision; otherwise, returning early is usually clearer.

### Keep parameters meaningful

Pass only what a function needs. Use a request object or parameter object when several values form one concept or the signature is becoming unstable. Do not hide ordinary required inputs in global state.

Use variadic, optional, or default parameters only when omission has an obvious and safe meaning.

### Return useful results

Return the value produced by an operation when the caller can use it. Avoid requiring callers to inspect mutated global state. Mutation of an explicit object is acceptable when it is idiomatic and ownership is clear.

Make absence distinguishable from failure. Use the language's conventional optional, nullable, result, or error mechanism consistently.

### Keep data conversion explicit

Separate persistence entities, input models, and output models when they have different responsibilities or exposure rules. Use named serialization and deserialization or mapping functions when conversion is non-trivial.

Do not expose database entities or internal framework objects accidentally through an API. Preserve deliberate differences such as IDs in output, mutable fields in input, and internal audit fields in storage.

## Naming

### Name by domain meaning

Prefer short, concrete names that use the language of the product: `Post`, `Customer`, `Proxy`, `Save`, `SignIn`, `Current`, `Filter`. Names should reveal responsibility without restating the entire type hierarchy.

Use conventional abbreviations only when they are broadly understood in the project or ecosystem. Apply capitalization consistently.

### Use nouns for data and verbs for behavior

- Types, components, and modules use nouns or noun phrases.
- Functions and methods use verbs or verb phrases.
- Boolean names express a condition, such as `active`, `exists`, `enabled`, or `hasAccess`.
- Collections use plural nouns.
- Factories communicate construction.
- Adapters and implementations identify their mechanism when distinction matters, such as `FileAdapter`, `JsonFormatter`, or `RedisStore`.

### Keep contextual names concise

Within a small, focused scope, concise names such as `req`, `res`, `ctx`, `cfg`, `repo`, or `svc` are acceptable when their meaning is obvious. At module boundaries or in broad scopes, prefer complete names.

Avoid vague names such as `data`, `manager`, `helper`, `util`, `common`, `process`, or `handle` unless the context makes the responsibility precise. Rename a concept instead of explaining an unclear name with a long comment.

### Keep terminology consistent across layers

Use the same domain term in routes, models, services, tests, configuration, and documentation. Do not alternate between synonyms such as `user`, `account`, and `customer` unless they are genuinely different concepts.

Framework suffixes such as `Controller`, `Service`, `Repository`, `Module`, `Dto`, or `Entity` are useful when they clarify roles. Follow the target ecosystem's casing and naming conventions rather than forcing Go casing into another language.

## Syntax and Formatting

### Optimize for scanning

Code should be visually regular. Use the official formatter for the language and avoid hand-aligned or ornamental formatting that the formatter will undo.

Default repository text conventions are:

- UTF-8;
- LF line endings;
- a final newline;
- no trailing whitespace;
- spaces for general text and configuration;
- language-standard indentation for source code; and
- a practical line-length target around 120 characters, without awkward wrapping.

### Prefer ordinary syntax

Use familiar language constructs before advanced metaprogramming, operator tricks, fluent chains, or dense functional expressions. Conciseness is valuable when it removes noise; it is harmful when it hides control flow or types.

Group related declarations and keep imports automatically formatted. Keep constants near the concept they configure. Use typed constants or enums for closed domain values when supported.

### Initialize clearly

Use zero values, defaults, collection literals, or constructors deliberately. Initialize collections before callers mutate them when the language requires it. Prefer explicit default configuration over defaults scattered through unrelated call sites.

### Comments explain intent

Write comments for constraints, non-obvious decisions, security reasoning, external contracts, or framework requirements. Do not narrate syntax. Keep comments current or remove them.

Public API documentation should follow the language's tooling conventions. A short README should explain purpose, prerequisites, commands, configuration, and how to run the project.

## Errors and Validation

### Treat errors as part of the design

Represent expected domain failures distinctly from unexpected infrastructure failures. Examples include invalid input, duplicate data, missing records, invalid credentials, unavailable dependencies, and malformed configuration.

Use typed errors, error codes, sealed results, exceptions, or the ecosystem's conventional equivalent. Preserve the original cause when adding context.

### Handle errors at the right boundary

Lower layers should return or throw meaningful failures. Application services may translate infrastructure details into domain-level failures. Transport layers translate those failures into HTTP responses, CLI messages, UI states, or job outcomes. Entry points decide process exit behavior.

Do not log the same error at every layer. Log where enough context exists and where the error is actually handled or terminates an operation.

### Validate close to ownership

Transport validation checks shape and parsing. Domain or service validation checks business rules. Persistence enforces durable constraints as a final safeguard.

Reject invalid input early. Keep validation readable and return a specific failure. Do not silently repair surprising input unless normalization is an explicit requirement.

### Never ignore important failures accidentally

Ignoring an error is acceptable only when the operation is intentionally best-effort or idempotent and the behavior is documented by the code. Otherwise propagate, translate, or handle it.

During construction and startup, do not continue with a failed required dependency. Optional dependencies must be explicitly modeled as optional.

## Data and Persistence

### Keep persistence behind a focused boundary

Repositories describe operations meaningful to the application, such as save, find, filter, or delete. They own query construction, ORM or driver details, eager loading decisions, transactions, and persistence-specific errors.

Avoid leaking query builders or database sessions through the service API unless the application is intentionally data-centric and the trade-off is understood.

### Use transactions around one logical change

When several writes must succeed or fail together, make the transaction boundary visible in the repository or application operation that owns the consistency rule.

### Make collection behavior predictable

Filtering, sorting, pagination, limits, and eager loading should be explicit. Apply safe defaults and upper bounds. Return stable response shapes, including an empty collection rather than an accidental null when appropriate for the API.

### Treat migrations and seeds as explicit lifecycle work

Schema migration and seed operations should be repeatable and invokable separately from serving traffic. Seeds should tolerate already-existing intended data or fail with a clear reason.

## APIs, Commands, and User-Facing Boundaries

### Keep adapters thin and consistent

Controllers, route handlers, commands, and UI event handlers should:

1. parse or bind input;
2. obtain request identity or context;
3. call one application operation;
4. translate its result or error.

They should not contain persistence queries or substantial business rules.

### Standardize response and failure shapes

Within one project, APIs should return consistent status, code, message, timestamp, payload, and pagination conventions as applicable. Centralize translation helpers and error interception when the framework supports it cleanly.

Do not expose raw internal errors, secrets, stack traces, or database details to clients.

### Make CLI behavior discoverable

Commands should have clear verb-based names, validate argument counts, print concise usage, and report failures through a consistent terminal path. Keep command parsing separate from the callable application behavior.

### Keep routes unsurprising

Use resource-oriented paths and conventional transport semantics unless the domain suggests a clearer command. Apply authentication and authorization visibly at the route or module boundary.

## Frontend and Client Applications

### Organize UI code by feature

Keep a feature's components, state, API access, validation, and tests together where the framework allows it. Put genuinely reusable visual primitives and platform services in focused shared areas. Do not move a component into a global shared directory merely because it is used twice inside the same feature.

### Keep components focused

A component should have one recognizable UI responsibility. Separate orchestration from presentation when the distinction makes behavior easier to understand or test, but do not create a container/presentation pair for every trivial component.

Keep templates or render functions readable. Move substantial data transformation, validation, and side-effect coordination into named functions, hooks, services, stores, or view models rather than embedding it in markup.

### Keep state close to its owner

Use local state for local behavior. Lift or centralize state only when several consumers need one authoritative source, it must survive navigation, or coordination has become difficult. Derived values should normally be computed from source state instead of stored separately.

Make loading, empty, success, validation, and failure states explicit. Avoid letting components infer important state from several loosely related flags when one clear model can represent it.

### Isolate remote access and side effects

Keep HTTP clients, storage, analytics, timers, browser APIs, and other effects behind focused services or hooks when they are reused or complicate testing. Components should request an application operation and render its state rather than knowing transport details.

Handle cancellation, stale responses, duplicate submissions, and cleanup when asynchronous behavior makes them possible. Do not add a complex state library or effect framework until ordinary component and service boundaries are insufficient.

### Build reusable UI deliberately

Prefer composition and clear inputs/outputs. Reusable components should own a stable visual or interaction concept, not a collection of unrelated boolean options. Keep accessibility, keyboard behavior, responsive behavior, and error feedback part of the component's normal definition of complete.

## Configuration and Secrets

### Configure through the environment

Runtime-dependent values belong in environment variables or an equivalent external configuration source. Parse them once into a typed configuration object near startup.

Provide safe development defaults only where they cannot weaken security or hide a missing production requirement. Mark database URLs, secrets, keys, and other required values as required.

### Keep a checked-in example

Document required configuration with a safe example file. Never commit real credentials, tokens, private keys, or environment-specific secret manifests.

### Pass configuration to its owner

Components receive the settings they need rather than repeatedly reading the environment. This keeps configuration discoverable and tests deterministic.

## Logging, Monitoring, and Runtime Behavior

### Use structured, contextual logging

Create component-scoped loggers or include stable context fields. Log lifecycle events and failures that matter operationally. Avoid noisy logs for every trivial internal call.

Support configurable log levels and a quiet mode where appropriate. Never log secrets, credentials, tokens, or sensitive payloads.

### Make health and metrics modular

Monitoring, metrics, and request interception should integrate at application boundaries instead of being scattered through business logic. Add them when the deployment context benefits from them; do not burden tiny local tools unnecessarily.

### Make lifecycle phases visible

Use explicit operations such as setup, configure, migrate, mount, serve, and shutdown when the application has those phases. Handle resource cleanup deterministically.

## Testing

### Test behavior at useful boundaries

Focus tests on observable behavior and important branches. Good targets include:

- application use cases;
- validation rules;
- format encoding and decoding;
- storage behavior;
- command execution adapters;
- API success and failure translation;
- authentication and authorization;
- pagination and filtering; and
- configuration parsing.

Do not write tests merely to increase line coverage. Do not leave empty placeholder tests.

### Replace external effects with small fakes

Use the same narrow boundaries designed into production code to substitute in-memory stores, fake repositories, mock command runners, test servers, or deterministic clocks. Keep fakes simple and local to the tests unless broadly reusable.

Restore any changed global dependency during test cleanup. Prefer instance isolation when parallel tests or application growth make globals unsafe.

### Keep tests readable

Name tests after behavior or scenario. Arrange inputs, execute one behavior, and assert the meaningful result. Use table-driven or parameterized tests for a set of equivalent cases.

Check both the returned result and the relevant error. Test success, expected domain failures, and propagation of dependency failures. Use exact assertions for stable contracts and type/category assertions where implementation detail should remain flexible.

### Use the right test level

- Unit tests cover isolated decisions and transformations.
- Integration tests cover real boundaries such as a database, HTTP stack, filesystem, or framework wiring.
- End-to-end tests cover a small number of critical user journeys.

Favor many fast focused tests and a smaller number of expensive integrated tests. A test suite should be runnable through one documented command.

## Dependencies and Frameworks

### Prefer the standard platform first

Use the language's standard library and framework capabilities when they solve the problem clearly. Add a dependency when it materially reduces complexity, improves correctness, or provides a well-maintained integration.

### Keep dependencies current and intentional

Pin or lock versions through the ecosystem's normal mechanism. Separate direct from transitive dependencies where supported. Remove unused packages. Review the maintenance, security, license, and operational impact of significant additions.

### Wrap unstable or invasive tools

Do not spread a vendor API across the application when a small adapter can contain it. Framework types may remain in the transport layer, ORM types in persistence, and cloud SDK types in infrastructure.

Do not wrap a stable library merely to rename every method. The boundary must add isolation or meaning.

## Build, Packaging, and Automation

### Provide a small command surface

Use the ecosystem's task runner, build tool, or package scripts to expose common operations such as:

- format;
- lint;
- test;
- build;
- run or serve;
- start and stop local infrastructure;
- migrate or seed;
- build an image; and
- deploy or bootstrap an environment.

Commands should be memorable, documented, and usable locally and in CI where practical.

### Build reproducibly

Keep builds deterministic through lockfiles, pinned base images or versions where appropriate, and explicit inputs. Use multi-stage container builds to keep runtime images small and exclude build tools and source that are not needed at runtime.

Run applications as non-root when practical, define health behavior, and avoid baking secrets into images.

### Keep CI focused

Trigger workflows only for relevant branches and paths when this saves work without skipping required validation. CI should use the same format, test, build, and packaging commands developers use locally.

Do not use CI as the first place a basic workflow can be executed.

## Infrastructure and Deployment

### Keep infrastructure declarative

Store deployment configuration, environment composition, and machine setup as version-controlled code. Separate reusable components from environment-specific composition.

A useful pattern is:

- reusable component definitions;
- environment modules or overlays;
- explicit namespaces and boundaries;
- patches for environment differences; and
- automated image or version updates.

Use the native mechanism of the platform—Kustomize overlays, Helm values, Terraform modules, Ansible roles, Compose files, or equivalents—without creating unnecessary custom machinery.

### Promote the same artifact

Build an application artifact once and vary its runtime configuration by environment. Keep development and production structurally similar while allowing deliberate differences in scale, domains, secrets, and policies.

### Make operations repeatable

Bootstrap, deploy, migrate, rollback, and local environment commands should be documented and automated. Prefer idempotent operations. A second run should either make no change or converge safely toward the desired state.

### Keep secrets out of declarative public state

Reference secrets through the platform's secret mechanism. If an example secret manifest is needed, use unmistakably fake placeholders and document how real values are supplied.

## Documentation

### Keep the README practical

At minimum, document:

- what the project does;
- prerequisites;
- how to configure it;
- how to build and run it;
- common commands;
- how to run tests; and
- important external access points or interfaces.

Keep setup steps executable and current. Prefer concise examples to long prose.

### Document decisions that are hard to rediscover

Record architectural decisions, surprising constraints, deployment assumptions, and public contracts. Do not duplicate information that is already obvious and authoritative in code or generated tooling.

Update documentation in the same change that alters the documented behavior.

## Git and Change Discipline

### Keep changes narrow and coherent

One change should pursue one purpose. Modify the smallest responsible area while completing all necessary tests, configuration, and documentation for that purpose.

Avoid unrelated refactoring. If a nearby structural problem blocks a clean change, improve it deliberately and explain why it belongs in scope.

### Preserve existing work

Inspect the working tree before editing. Treat unfamiliar changes as user-owned. Never discard or overwrite them merely to simplify an implementation.

### Write useful history

Commits should represent coherent working steps and use short messages that describe the outcome. Avoid noisy formatting-only changes mixed with behavior changes unless formatting is the task.

Do not commit generated files, local configuration, secrets, binaries, caches, or editor state unless the project intentionally tracks them.

## Instructions for Coding Agents

### Before changing code

1. Read repository instructions, the README, build files, dependency manifests, and relevant configuration.
2. Inspect the complete path of the behavior: entry point, composition, feature logic, boundary adapters, tests, and deployment impact.
3. Search for the project's existing solution to the same kind of problem.
4. Check the working tree and preserve unrelated changes.
5. State any assumption that could materially affect behavior or architecture.

### While designing

1. Start with the simplest solution consistent with existing structure.
2. Keep entry points and adapters thin.
3. Put business decisions in the feature or application service that owns them.
4. Add an abstraction only at a meaningful boundary.
5. Prefer explicit dependency flow and ordinary control flow.
6. Consider error, configuration, testing, and operational behavior with the main path.
7. Do not introduce a new framework, library, architectural layer, or repository-wide convention without a clear need.

### While implementing

1. Follow local naming and formatting first, then this guide.
2. Keep public APIs small and intentional.
3. Use early returns and specific errors.
4. Keep data transformations and side effects visible.
5. Add or update focused tests for changed behavior.
6. Update nearby documentation and examples when their truth changes.
7. Avoid speculative generalization for hypothetical future requirements.

### Before declaring completion

1. Run the formatter and relevant static checks.
2. Run targeted tests, then the broader appropriate suite.
3. Build the affected executable or package.
4. Validate configuration or deployment files with native tooling when changed.
5. Re-read the diff for accidental scope, weak names, ignored errors, secrets, stale comments, and unrelated formatting.
6. Report what changed, what was verified, and any remaining limitation.

Never claim success based only on reading the code. Provide fresh verification evidence proportional to the risk of the change.

## Default Project Shape

Do not create every directory upfront. Add them as responsibilities appear. A medium-sized application will often evolve toward this conceptual shape:

```text
project/
  entrypoints/          # executable, server, worker, CLI, or UI bootstrap
  features/             # product-focused modules
    feature-a/
      model
      service
      repository
      adapter
      module
      tests
  platform/             # shared technical capabilities
    config
    logging
    auth
    database
    cache
    web-or-api
  deployment/           # containers and declarative infrastructure
  scripts-or-tasks/     # repeatable development and operations commands
  docs/
  README.md
  dependency-manifest
  lockfile
  environment-example
  editor-configuration
```

Use names conventional to the language and framework. For example, `cmd` and `internal` may be right in Go, `src/main` and feature packages in Spring, application packages in Python, and `src/app/features` in Angular. Preserve the responsibilities, not the literal directory names.

## Checklists

### Starting a project

- Define the smallest useful scope.
- Choose the ecosystem's conventional layout.
- Add formatting and editor defaults.
- Create a thin executable entry point.
- Establish one visible composition root.
- Parse runtime configuration into a typed object.
- Add a safe environment example and ignore local secrets.
- Expose format, test, build, and run commands.
- Write a practical README.
- Add containerization or deployment only when the project needs it.

### Adding a feature

- Identify the feature that owns the behavior.
- Define input, output, and domain failures.
- Keep transport details at the edge.
- Put orchestration and rules in a service or use case.
- Put external effects behind meaningful boundaries.
- Use an explicit transaction for one atomic change.
- Test success, validation, and dependency failure paths.
- Update routes, configuration, documentation, and deployment only where required.

### Reviewing code

- Can the main behavior be followed without framework archaeology?
- Are names concrete and consistent with the domain?
- Does every file, type, and function have a clear responsibility?
- Are dependencies visible and directed inward toward application behavior?
- Are interfaces narrow and justified?
- Is control flow direct, with failures handled early?
- Are errors specific and translated at the correct boundary?
- Are secrets and environment differences externalized?
- Do tests verify behavior rather than implementation trivia?
- Does the change include everything necessary without unrelated scope?

## Final Principle

Build software that is easy to trace, easy to replace at its boundaries, and easy to operate. Prefer a modest design whose responsibilities are obvious over an impressive design that must be explained. Add structure in response to real complexity, and keep that structure close to the product concepts it serves.
