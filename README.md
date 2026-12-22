[![build-test](https://github.com/benday-inc/download-latest-artifact/actions/workflows/test.yml/badge.svg)](https://github.com/benday-inc/download-latest-artifact/actions/workflows/test.yml)

# Download the latest artifact from a GitHub workflow

Written by Benjamin Day  
Pluralsight Author | Microsoft MVP  
https://www.benday.com  
https://www.benday.com/honest-cheetah  
info@benday.com  
YouTube: https://www.youtube.com/@_benday  

*Got ideas for GitHub Actions you'd like to see? Found a bug? Let us know by submitting an issue https://github.com/benday-inc/download-latest-artifact/issues. Want to contribute? Submit a pull request.*

This action helps you to download an artifact from another GitHub workflow.  The out-of-the-box download artifact action from GitHub only allows you to download artifacts from a job in the current workflow.  This action gets around this restriction.  The workflow can even be hosted in another GitHub account.  

The action downloads the latest artifact from the last successful workflow run executed against the provided branch.  Failed workflow runs are ignored.  Workflow runs against branches other than the supplied branch are ignored.  

NOTE: if you want to download the artifact from a specific pipeline run instance (run id), use the [Download artifact from a github workflow run](https://github.com/marketplace/actions/download-artifact-from-a-github-workflow-run).

## What's new in v3

- Action now runs on **Node 24** (was Node 12). Self-hosted runners must have Node 24 available; GitHub-hosted runners are unaffected.
- Modernized dependencies: `@actions/core` 2.x, `axios` 1.x, `jest` 30, `prettier` 3, `eslint` 9 (flat config), `@typescript-eslint` 8.
- 0 npm vulnerabilities.

**Migration:** consumers should switch from `uses: benday-inc/download-latest-artifact@v2` to `@v3`.

## Usage

To download an artifact from a workflow:  
```yaml
- name: download workflow artifact
  uses: benday-inc/download-latest-artifact@v3
  with:
     token: '${{ secrets.TOKEN_WITH_PERMISSIONS }}'
     repository_owner: 'benday'
     repository_name: 'actionsdemo'
     workflow_name: 'my-workflow'
     branch_name: 'main'
     artifact_name: 'build-output'
     download_path: '${{ github.workspace }}/temp'
     download_filename: 'actionsdemo-artifact.zip'
```

The token only needs read access to GitHub Actions on the repository that has the artifact: the action lists that repository's workflows, workflow runs and artifacts, then downloads the artifact zip. If the artifact is in the same repository as the running workflow, the built-in `${{ secrets.GITHUB_TOKEN }}` is enough as long as the job has the `actions: read` permission. For any other repository, use a personal access token: fine-grained with read-only Actions permission on that repository, or classic with the `repo` scope.

----
## Action Spec:

### Environment variables
- None

### Inputs
- `token` - GitHub token for the target repository
- `repository_owner` - name of the repository account owner
- `repository_name` - name of the repository
- `workflow_name` - name of the workflow that created the artifact
- `branch_name` - name of the branch that the workflow should run off of
- `artifact_name` - name of artifact to download
- `download_path` - location on the agent to download the artifact to.
- `download_filename` - download the artifact file as this filename

### Outputs
- None

## Other GitHub Actions from Benjamin Day Consulting

- [deploy-ef-core-migration](https://github.com/benday-inc/deploy-ef-core-migration): deploy EF Core migrations from compiled DLLs
- [set-property-value-in-appsettings](https://github.com/benday-inc/set-property-value-in-appsettings): set a property value in a JSON file
- [edit-dbconnstr-in-appsettings](https://github.com/benday-inc/edit-dbconnstr-in-appsettings): set a connection string in appsettings.json
- [download-artifact](https://github.com/benday-inc/download-artifact): download an artifact from a specific workflow run
