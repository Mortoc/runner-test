# Runner Test

Test repository for GitHub Actions self-hosted runner on Tekla.

## Purpose

This repository contains a simple GitHub Actions workflow to verify that the self-hosted runner is working correctly.

## Workflow

The workflow runs on push, PR, or manual dispatch and performs:
- System information check (hostname, OS, CPU, memory)
- Runner environment validation
- Nix availability test
- Simple build test

## Running the Test

You can trigger the workflow by:
1. Pushing to main branch
2. Creating a pull request
3. Using the "Run workflow" button in the Actions tab

## Expected Output

The workflow should:
- Run on the self-hosted runner (Tekla)
- Display system information showing NixOS environment
- Complete successfully with all steps passing
