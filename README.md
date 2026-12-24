# SF Esports Arena — POINT TABLE deployment

This repository contains the verified original standalone POINT TABLE Apps Script source copied from `sfesportsarena/point-table` (main).

## Deployment target

The workflow deploys to the existing Google Apps Script project configured in `.clasp.json`. It does not create a new Apps Script project or change spreadsheet IDs.

## Required GitHub Actions secret

Before running the workflow, add the existing Apps Script clasp credential JSON as a repository Actions secret:

1. Open **Settings → Secrets and variables → Actions**.
2. Choose **New repository secret**.
3. Name it exactly `CLASPRC_JSON`.
4. Paste the clasp credential JSON as its value.

Never commit the credential file or paste its contents into an issue or chat.

## Run deployment

1. Open **Actions → Deploy original POINT TABLE to Google Apps Script**.
2. Choose **Run workflow** on branch `main`.
3. Enter `DEPLOY` in the confirmation field.
4. Run the workflow and inspect the job log.

The workflow checks the exact project ID, manifest, approved nine-file source set, JavaScript syntax, and presence of the credential before running `clasp push --force`.

## Important note about remote-only files

`clasp push --force` pushes the approved local files, but it does not guarantee deletion of Apps Script files that exist remotely and are absent locally. After a successful push, inspect the Apps Script editor. Any leftover integration files must be backed up and explicitly removed in a separate cleanup step.

## Repository visibility

This repository currently follows the visibility selected when it was created. Source code is visible to anyone if the repository is public. Do not add credentials, API keys, or private registration data to this repository.
