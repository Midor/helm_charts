# Helm charts

This repository publishes Helm charts from `charts/`. Read the chart's
`Chart.yaml`, values and templates together before editing. Check changes
with `helm lint charts/<chart>` and `helm template charts/<chart>` using
representative, non-sensitive values.

The [release workflow](.github/workflows/release.yml) runs on pushes to
`main`. Review the chart version when changing published chart content.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before making changes.
