# CHANGELOG

## Emoji Cheatsheet
- :pencil2: doc updates
- :bug: when fixing a bug
- :rocket: when making general improvements
- :white_check_mark: when adding tests
- :arrow_up: when upgrading dependencies
- :tada: when adding new features

## Version History

### Pending Release

### v2.19.0 - 2026-12-31

- :bug: The feature height was the altitude above ground - it is now `altitudeMsl` converted to the height above the WGS84 ellipsoid that CoT expects

### v2.18.0 - 2026-12-25

- :arrow_up: Update `@tak-ps/node-safeurl` to v1.11.0 - guards the connect address against DNS rebinding and drops credential headers on a cross-origin redirect
- :rocket: Pass the tag name to the release workflow through the environment & add a `.dockerignore`

### v2.17.0

- :arrow_up: Update Core Dependencies

### v2.16.0

- :arrow_up: Update `@tak-ps/etl` to 11.x - Output schemas are published as named schemas, as required by CloudTAK v14
- :arrow_up: Migrate to TS7 for blazing build times
- :arrow_up: Migrate off ESLint onto OXLint for blazing lint times
- :bug: Fix numerous small bugs in the codebase surfaced by OXLint

### v2.15.0

- :rocket: Migrate to use Turf instead of internal functions for geospatial calculations

### v2.14.0

- :tada: Add optional `DroneSensePartnerKey` environment variable sent as the `x-partner-key` header

### v2.13.0

- :arrow_up: Update Core Dependencies

### v2.12.0

- :rocket: Add Capabilities document
- :arrow_up: Update GH Actions

### v2.11.0

- :arrow_up: Update Core Dependencies

### v2.10.0

- :arrow_up: Update Core Dependencies

### v2.9.0

- :arrow_up: Update Core Dependencies

### v2.8.0

- :arrow_up: Update Core Dependencies

### v2.7.0

- :arrow_up: Update Core Deps

### v2.6.0

- :rocket: Add Sensor FOV

### v2.5.0

- :arrow_up: Update Core Dependencies

### v2.4.0

- :arrow_up: Update Core Dependencies

### v2.3.0

- :arrow_up: Update Core Deps

### v2.2.0

- :arrow_up: Update Core Deps

### v2.1.0

- :arrow_up: Update Core Deps

### v2.0.2

- :arrow_up: Update Core Deps

### v2.0.1

- :rocket: Use unified `env()` call

### v2.0.0

- :tada: Update to `CloudTAK@v6`

### v1.3.0

- :tada: Add capabilities API

### v1.2.0

- :arrow_up: Update to latest Base Library
- :rocket: Start to add Video Config Properties

### v1.1.0

- :rocket: Include `video` Key
- :rocket: Include `video` Associated Link

### v1.0.1

- :rocket: Initial to Feature conversion

### v1.0.0

- :tada: Initial Commit
