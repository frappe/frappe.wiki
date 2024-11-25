## Using Shared GitHub Actions in Frappe

GitHub Actions provide a powerful way to automate workflows in your repositories. Frappe has implemented shared workflows to streamline common tasks across its projects. Here's how to use these shared actions effectively:

### Available Shared Actions

Frappe currently offers the following shared GitHub Actions:

1. **Type Checking**
2. **Server Testing**
3. **Migration Testing**
4. **UI Testing**

### Type Checking Workflow

The type checking workflow is designed to run MyPy on your codebase. To use this workflow:

1. Create a workflow file in your repository (e.g., `.github/workflows/type-check.yml`)
2. Add the following content:

```yaml
name: Type Check

on:
  pull_request:
  workflow_dispatch:

jobs:
  typecheck:
    name: Types
    uses: frappe/frappe/.github/workflows/_base-type-check.yml@develop
```

This workflow will automatically run type checking on pull requests and can be manually triggered.

### Server Testing Workflow

The server testing workflow runs your project's tests against both MariaDB and PostgreSQL. To implement this workflow:

1. Create a workflow file (e.g., `.github/workflows/tests.yml`)
2. Add the following content:

```yaml
name: Tests

on:
  pull_request:
  workflow_dispatch:

jobs:
  test:
    name: Tests
    uses: frappe/frappe/.github/workflows/_base-server-tests.yml@develop
    with:
      enable-postgres: true
      parallel-runs: 2
      disable-socketio: true
      disable-redis-socketio: true
```

### UI Testing Workflow

To implement the UI testing workflow:

1. Create a workflow file (e.g., `.github/workflows/ui-tests.yml`)
2. Add the following content:

```yaml
name: UI

on:
  pull_request:
  workflow_dispatch:

jobs:
  test:
    name: UI Tests
    uses: frappe/frappe/.github/workflows/_base-ui-tests.yml@develop
    with:
      parallel-runs: 3
```

This workflow will run UI tests using Cypress against a MariaDB database.

### Customization Options

The shared workflows offer several customization options:

#### Tests Base Workflow

- **fake-success**: Set to `true` to simulate a successful run without actually executing tests (default: `false`)
- **python-version**: Specify the Python version to use (default: '3.12')
- **node-version**: Set the Node.js version for the workflow (default: 20)
- **parallel-runs**: Define the number of parallel test runs (default: 2)
- **enable-postgres**: Set to `true` to run tests against both MariaDB and PostgreSQL (default: `false`)
- **enable-coverage**: Enable coverage reporting (default: `false`)

#### Migration Base Workflow

- **fake-success**: Set to `true` to simulate a successful run without actually executing the patch (default: `false`)
- **python-version**: Specify the Python version to use (default: '3.10')
- **node-version**: Set the Node.js version for the workflow (default: 20)

#### UI Tests Base Workflow

- **fake-success**: Set to `true` to simulate a successful run without actually executing UI tests (default: `false`)
- **python-version**: Specify the Python version to use (default: '3.12')
- **node-version**: Set the Node.js version for the workflow (default: 20)
- **parallel-runs**: Define the number of parallel test runs (default: 2)
- **enable-coverage**: Enable coverage reporting for UI tests (default: `false`)

To use these options, include them in the `with` section of your workflow file. For example:

```yaml
jobs:
  test:
    name: Tests
    uses: frappe/frappe/.github/workflows/_base-server-tests.yml@develop
    with:
      python-version: '3.12'
      node-version: 20
      parallel-runs: 4
      enable-postgres: true
      enable-coverage: true
```

By customizing these options, you can tailor the shared workflows to suit the specific needs of your Frappe project while maintaining consistency across different repositories.

## Complete Examples

- https://github.com/frappe/frappe/blob/develop/.github/workflows/server-tests.yml
- https://github.com/frappe/frappe/blob/develop/.github/workflows/ui-tests.yml

## TIP: Use these for checks
```
Server / Migration / Success
Server / Tests / Success
UI / Tests (Cypress) / Success
```

Additionally, typically: 

```
Linters / Pre Commit
```

## TIP: Capture and run on upstream changes

You're counting on that a collaborative upstream developer adds the `trigger-downstream-ci` label to a PR according to risk asessment.

1. Catpture the event in your flow
```yaml
  repository_dispatch:
    types: [frappe-framework-change]  # capture this event
```
2. Add your repo to the emitter, inside: https://github.com/frappe/frappe/blob/develop/.github/workflows/server-tests.yml

```yaml
  dispatch:
    runs-on: "ubuntu-latest"
    needs: [test, migrate]
    if: ${{ contains( github.event.pull_request.labels.*.name, 'trigger-downstream-ci') }}
    strategy:
      matrix:
        repo:
          # add your repo here
          - frappe/erpnext
          - frappe/lending
          - frappe/hrms
    steps:
      - name: Dispatch Downstream CI (if supported)
        uses: peter-evans/repository-dispatch@v3
        with:
          token: ${{ secrets.CI_PAT }}
          repository: ${{ matrix.repo }}
          event-type: frappe-framework-change
          client-payload: '{"frappe_sha": "${{ github.sha }}"}'
```

3. Ensure the user behind the token `secrets.CI_PAT` has proper permissions
See: https://github.com/peter-evans/repository-dispatch?tab=readme-ov-file#token