# deploy-action

A GitHub Action that deploys or rolls back a Docker app by running
[app-deploy](https://github.com/alfatron-tr/server-scripts/tree/main/app-deploy) (a private repository)
on its server over SSH.

```yaml
name: Deploy to server

on:
  workflow_dispatch:
    inputs:
      tag:
        description: "Image tag (sha-1a2b3c4) or rollback. Empty: the image of the selected branch's latest commit."
        required: false

concurrency: production_environment

permissions: {}

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: alfatron-tr/deploy-action@v1
        with:
          project: portal
          tag: ${{ inputs.tag }}
          server: deployer@203.0.113.10
          private-key: ${{ secrets.APP_DEPLOY_SSH_KEY }}
          known-hosts: ${{ vars.SSH_KNOWN_HOSTS }}
```

## Inputs

| Input | Required | Description |
|-------|----------|-------------|
| `project` | yes | The app's directory in `/opt/apps` on the server. |
| `tag` | no | The image tag (`sha-<commit>`) or `rollback`. Empty deploys the image of the commit the workflow runs on. |
| `server` | yes | The deploy user and server, e.g. `deployer@203.0.113.10`. |
| `private-key` | yes | The deploy user's private SSH key. |
| `known-hosts` | yes | The server's `known_hosts` line(s). SSH refuses to connect to a server whose key isn't listed. |

## Setup

Each repository that deploys needs:

- **Secret `APP_DEPLOY_SSH_KEY`:** the private SSH key the deploy user accepts (one per server).
- **Variable `SSH_KNOWN_HOSTS`:** the server's host key, as a line like `203.0.113.10 ssh-ed25519 AAAA…`.
  Copy it from a computer that already connects to the server (`ssh-keygen -F 203.0.113.10`), or build it
  on the server: `echo "203.0.113.10 $(cut -d' ' -f1,2 /etc/ssh/ssh_host_ed25519_key.pub)"`.
  The host in the line must match the host in `server`. Update it if the server's host keys change (for
  example after a reinstall): until then, deploys fail with "Host key verification failed".

```bash
gh secret set APP_DEPLOY_SSH_KEY -R <owner>/<repo> < <private key file>
gh variable set SSH_KNOWN_HOSTS -R <owner>/<repo> --body "<host> <key type> <key>"
```

On a paid GitHub plan they can be set once as organization secret and variable instead, limited to
private repositories. On GitHub Free, private repositories can't use organization secrets or variables.

## What it does

It checks the inputs (only plain project names and tags reach the server's shell), writes the key and the
known hosts to a temporary directory, and runs
`ssh <server> sudo /usr/local/sbin/app-deploy <project> <tag>`. The temporary directory is deleted
afterwards.

## Releases

Projects use the `v1` tag. After a change that keeps the inputs compatible, tag the release (`v1.0.1`…)
and move `v1` to it:

```bash
git tag v1.0.1 && git tag -f v1 && git push origin v1.0.1 && git push -f origin v1
```
