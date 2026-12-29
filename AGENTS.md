# AGENTS.md

The engine-agnostic Process Engine API, published to Maven Central. `api` holds the contract, `api-impl` the building blocks that the engine adapters share.

- **Verify gate:** `./mvnw clean verify -B -ntp -T4` with JDK 21.
- **Every adapter implements `api`**, each in its own repository. A new abstract method or a changed signature breaks all of them, so prefer additions with a default.
- **Keep `api` free of engine types.** Engine-specific input and output goes through restrictions and metadata, as `docs/restrictions-and-metadata.md` explains.
- **Update the page in `docs/`** that covers the API you change.
- **Branch from `develop`** and target it with pull requests. A push to `master` publishes a release.
