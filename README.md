# show-repo-collaborators

A shell script to list GitHub repository collaborators or contributors using the GitHub REST API.

## Features

- Lists collaborators with their permission levels (requires push access).
- Lists contributors for public repositories without authentication.
- Outputs formatted user access details for auditing or reporting.
- Easy to use with repository name and GitHub token (if needed).

## Prerequisites

- `curl` installed on your system.
- `jq` command-line JSON processor installed.
- A GitHub Personal Access Token (PAT) if you want to list collaborators for private repositories or need authenticated access.

## Usage

```bash
./list-users.sh <owner>/<repo> [token]
