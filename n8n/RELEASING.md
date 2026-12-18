# Release and maintain

Use Node.js 22.16+ in this directory:

```sh
npm ci --ignore-scripts
npm test
npm pack
node scripts/check-package.cjs
```

Install the resulting tarball in a disposable self-hosted n8n instance. Import the support-routing example, select a credential, and check the normal and separate error outputs before publishing.

Releases publish to the public npm registry (`--access public --provenance`) through GitHub Actions (`.github/workflows/release.yml`) in the `valen` environment (`NPM_TOKEN`): after the source commit is approved on `main`, push a matching `n8n-v<version>` tag. Keep registry credentials in the protected GitHub environment and outside the repository.

After publishing, install the exact version from npm in a fresh environment and load the node and credential. npm publication and n8n Cloud verification are separate: describe this package as a self-hosted community node until Cloud verification is granted.

For upgrades, update the package version and User-Agent together, build and publish a new version, and run a sample workflow before reconnecting actions. Keep the previous version available for rollback.
