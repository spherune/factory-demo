# Spherune Factory demo

This repository ships a static Pages fixture and its Factory CI and staging promotion workflows. The hosted jobs use a checksum-pinned Linux AMD64 `factoryctl` release asset from `spherune/factory-demo`.

Run `./scripts/check` to verify the scripts, lock and fixture. Build the content image with `docker build .` when packaging the Pages release.

Factory CI records the checked revision in `factory-evidence-<sha>-<attempt>`. Staging promotion runs from protected `main`, takes a passing CI run ID and approved release digest, and publishes `factory-promotion-<run>-<attempt>`. Use the same promotion ID when retrying an approved deployment.

The lock records a release tag, the asset's SHA-256 and the platform compiler commit used to seal the Pages release. Replace both zero pins before running CI for the first time. Staging approval, sealed inputs, target configuration and deployment credentials are managed privately by the Spherune operators.
