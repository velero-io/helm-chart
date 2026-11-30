Here is an instruction about the Velero helm charts release.

It involves Helm charts version control and branch control.

### Helm Charts Version Control

Our Helm charts are released under two scenarios:
- **Velero Release:** When Velero itself is released.

- **Chart Updates:** When there are updates specific to the Helm charts.

The version is defined in [Chart.yaml](Chart.yaml).

#### Guidelines
To comply with the [Semantic Versioning (semver)](https://semver.org/#summary) rule, follow these instructions:
- **Velero Release:**
  - For each Velero minor version release, increase the major version of the Helm charts. For example, if Velero v1.13.0 is released, the Helm charts version becomes 6.0.0; for Velero v1.14.0, it becomes 7.0.0.
  
  - For each Velero patch version release, increase the minor version. For instance, for Velero v1.13.1, the Helm charts version is 6.1.0; for Velero v1.13.2, it's 6.2.0.
- **Helm Charts Updates:**
  - For breaking changes, increase the major version.
  
  - For added functionality, increase the minor version.
  
  - For bug fixes, increase the patch version.

#### Note:
Breaking changes are only allowed for the **latest Helm version**. This restriction ensures that older Helm versions do not have higher major versions than newer ones, preventing helm upgrade issues.

### Branch Control

Follow these rules for branch control:
- Our main branch should always align with the latest Velero major version. For example, if Velero v1.13 is the latest major version, any updates in the main branch should target Velero v1.13.

- The `main` branch publishes the current chart line. Create a maintenance branch only when an older line needs a new release; configure that branch for the root chart before enabling its release trigger.

- Submit PRs for the newest Velero release to `main`. Submit older-line fixes to an existing maintenance branch if that line is actively maintained.

These guidelines ensure consistency and version control for our Helm charts releases.

### Publishing from the new repository

The chart occupies the repository root. Every release must bump `version` in `Chart.yaml`; `appVersion` tracks Velero independently. The release workflow publishes only on a new chart version and creates a GitHub Release, updates the `gh-pages` index, pushes the chart to GHCR, and deploys GitHub Pages.

The initial push of `main` does not publish until the repository variable `CHART_RELEASE_ENABLED` is set to `true` or the release workflow is run manually. Push the existing `gh-pages` branch to the new repository before enabling publication so its historical index remains available. The index contains URLs to historical assets in `vmware-tanzu/helm-charts`, so keep those releases online or backfill the assets. In the new repository settings, make `main` the default branch, select **GitHub Actions** as the Pages source, enable Actions and package publishing, then run the release workflow manually once. Set `CHART_RELEASE_ENABLED=true` for subsequent automatic releases. The new repository needs `contents: write`, `packages: write`, `pages: write`, and `id-token: write` permissions, as configured in the release workflow. Check that the `ghcr.io/velero-io/charts/velero` package is publicly readable.

After publishing, test the Pages index, a pull of the new chart version, a pull of an older indexed version, and an OCI pull. Do not archive the old repository or disable its Pages site until existing users have migrated their Helm repository URL.

The migration commit bumps the chart from 12.2.5 to 12.2.6 to create the first release at the new address. Before enabling automatic publishing, verify that the new release includes the expected archive and that the Pages index retains older entries. This repository carries the original 265 chart tags and the historical `gh-pages` index, but GitHub Release attachments and GHCR packages must be kept at the old location or migrated separately.
