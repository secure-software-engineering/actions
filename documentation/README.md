# Actions for deploying documentations using mkdocs

## Documentation Preview on Pull Requests

The **handle-pr-preview** action creates a preview of a documentation in a pull request.
It creates a temporary documentation deployment accessible via a unique URL.
After the pull request is merged or closed, the action deletes the corresponding preview.

A possible workflow **doc_preview.yml** can look like this:
```yaml
name: Documentation Preview

on:
  pull_request:
    types:
      - opened
      - closed
      - synchronize
      - reopened
    paths:
      - mkdocs.yml
      - docs/**
      - .github/workflows/documentation-pr-preview.yml

concurrency:
  group: gh-pages

jobs:
  deploy-preview:
    name: Preview documentation
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write        # for posting a comment

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0         # mike needs full history to push to gh-pages

      - name: Create Documentation Preview
        uses: secure-software-engineering/actions/documentation/pr-preview@develop

```
This workflow triggers when there are changes in documentation related files.
It creates a preview that is accessible via `https://<username>.github.io/<repository>/<preview-name>`.
Observe that the URL contains the **preview-name**.
Hence, you should make sure that the name relates to the current pull request, e.g. you can use the pull request's number or the source branch.

Possible options:
- **preview-name**: A name for the preview. This name must not contain any spaces and should relate the current pull request (required)
- **preview-title**: A title for the preview. This title does not need to relate to the current pull request or the preview name (required)
- **gh-pages-branch**: The branch name where the GitHub pages are deployed to (optional, default: gh-pages)
- **enable-comment**: If 'true', the action adds a comment to the pull request that links the most recent preview. The comment is recreated after each commit that triggered the action (optional, default: true)

The comment lists links to the pages whose Markdown sources under `docs-dir` are added/modified/deleted/renamed by the PR, comparing the latest commit against the base branch (`git diff`). It is recreated on every push, so it always shows the full set of pages touched by the PR. Changes to other files under `docs-dir` (images, snippets) and to `mkdocs.yml` are mentioned as notes.



# Deploy Snapshot to GitHub Pages

The **handle-deployment** action deploys documentation versions to GitHub Pages using mike. 
It provides functionalities to create temporary versions that are updated with each new deployment and to create persistent documentation versions.

Assume we have a Maven project with the following setup:
- We have a branch **develop** that consists of the current development state (denoted with *SNAPSHOT*)
- When we push to the **develop** branch, we want to create a temporary documentation version that consists of the current development state
- When we create a tag (for example for a new release), we want to create a stable/persistent version

A possible workflow **doc_snapshot_deployment.yml** for the temporary SNAPSHOT versions can look like this:
```yaml
name: Deploy Documentation Snapshot

on:
  push:
    branches:
      - develop
      
concurrency:
  group: gh-pages

jobs:
  deploy-snapshot:
    name: Deploy documentation snapshot
    runs-on: ubuntu-latest
    
    # These permissions are needed to push and deploy the pages files
    permissions:
      contents: write

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      # We assume Maven is used. For other build tools, adapt this step
      - name: Extract Maven Version
        id: version
        run: |
          VERSION=$(mvn help:evaluate -Dexpression=project.version -q -DforceStdout)
          echo "version=$VERSION" >> $GITHUB_OUTPUT

      - name: Deploy Snapshot Documentation
        uses: secure-software-engineering/actions/documentation/handle-deployment@develop
        with:
          name: ${{ steps.version.outputs.version }}
          title: ${{ steps.version.outputs.version }}
```

This workflow triggers when there is a push/merge to the **develop** branch.
It creates a temporary documentation version with the current project version from the pom files.

Additionally, a possible workflow **doc_stable_deployment.yml** may look like this:
```yaml
name: Deploy Stable Documentation

on:
  # Trigger on arbitrary created tags
  push:
    tags:
      - '*'

concurrency:
  group: gh-pages

jobs:
  deploy-doc-stable:
  name: Deploy Stable Documentation
  runs-on: ubuntu-latest

  # These permissions are needed to push and deploy the pages files
  permissions:
    contents: write

  steps:
    - name: Checkout Repository
      uses: actions/checkout@v4
      with:
        # Check out the current created tag
        ref: ${{ github.ref }}
        fetch-depth: 0

    - name: Deploy Stable Documentation
      uses: secure-software-engineering/actions/documentation/handle-deployment@develop
      with:
        # We use the tag as name and title (e.g. x.y.z) and make the deployment stable
        # s.t. future deployments do not override this version
        name: ${{ github.ref_name }}
        title: ${{ github.ref_name }}
        stable: true
```

This workflow triggers when a new arbitrary tag is created.
It creates a stable documentation version with the tag's name that is not overridden by future deployments.

Possible options:
- **version**: Name of the documentation version. It must not contain spaces and is part of the final URL (required)
- **title**: Title shown in the version selector (optional, default: the version)
- **pages-branch**: The branch name where the GitHub pages are deployed to (optional, default: gh-pages)
- **docs-dir**: Same as in mkdocs.yml (optional, default: docs)
- **pip_dependencies**: Space-separated list of additional pip packages to install (optional)
- **latest**: Which version the `latest` alias (and the root URL) points to (optional, default: `auto`)
  - `auto`: the highest deployed release (`x.y.z` / `vx.y.z`, compared by version order - deploying an older backport release does not move it). While no release exists, it follows the most recent deployment.
  - `true`: always point `latest` to this version
  - `false`: never touch the alias

PR previews never become `latest`.
