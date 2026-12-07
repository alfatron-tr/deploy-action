# deploy-action

A GitHub Action that builds a Docker app's image and deploys it, or rolls it back, by running
[app-deploy](https://github.com/alfatron-tr/server-scripts/tree/main/app-deploy) (a private repository)
on its server over SSH.

Every project uses the same workflow, `.github/workflows/deploy.yml`:

```yaml
name: Deploy

on:
  workflow_dispatch:
    inputs:
      tag:
        description: "Empty: build and deploy the selected branch's latest commit. Or an existing image tag (sha-1a2b3c4), or rollback."
        required: false

concurrency: production_environment

permissions:
  contents: read
  packages: write

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: alfatron-tr/deploy-action@v2
        with:
          tag: ${{ inputs.tag }}
          server: ${{ vars.APP_DEPLOY_SERVER }}
          private-key: ${{ secrets.APP_DEPLOY_SSH_KEY }}
          known-hosts: ${{ vars.SSH_KNOWN_HOSTS }}
```

It runs only when started by hand (Actions → Deploy → Run workflow):

| Tag | What happens |
|-----|--------------|
| empty | Builds `ghcr.io/<owner>/<repo>:sha-<commit>` for the selected commit, unless it exists, and deploys it. |
| `sha-1a2b3c4` | Deploys that existing image. |
| `rollback` | Goes back to the previously deployed image. |

## Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `tag` | | See above. |
| `server` | (required) | The deploy user and server, e.g. `deployer@203.0.113.10`. |
| `private-key` | (required) | The deploy user's private SSH key. |
| `known-hosts` | (required) | The server's `known_hosts` line(s). SSH refuses to connect to a server whose key isn't listed. |
| `project` | the repository's name | The app's directory in `/opt/apps` on the server. |
| `dockerfile` | `docker/prod/Dockerfile` | The Dockerfile to build. |
| `context` | `.` | The build context. |
| `build-args` | | Build arguments, one `NAME=value` per line. |
| `build-secrets` | | Build secrets, one `id=value` per line, for `RUN --mount=type=secret,id=…`. |
| `build` | `true` | `false` when the workflow builds and pushes the image itself, in earlier steps. |
| `token` | `github.token` | Pushes the image; needs the `packages: write` permission. |

For example, an image that needs a private Composer package and the commit it was built from:

```yaml
          build-args: |
            REVISION=${{ github.sha }}
          build-secrets: |
            composer_auth=${{ secrets.COMPOSER_AUTH }}
```

Steps before the action can prepare the build, e.g. check out a second repository into the context.

## Setup

Each repository that deploys needs:

- **Variable `APP_DEPLOY_SERVER`:** the deploy user and server, like `deployer@203.0.113.10`.
- **Secret `APP_DEPLOY_SSH_KEY`:** the private SSH key the deploy user accepts (one per server).
- **Variable `SSH_KNOWN_HOSTS`:** the server's host key, as a line like `203.0.113.10 ssh-ed25519 AAAA…`.
  Copy it from a computer that already connects to the server (`ssh-keygen -F 203.0.113.10`), or build it
  on the server: `echo "203.0.113.10 $(cut -d' ' -f1,2 /etc/ssh/ssh_host_ed25519_key.pub)"`.
  The host in the line must match the host in `APP_DEPLOY_SERVER`. Update it if the server's host keys
  change (for example after a reinstall): until then, deploys fail with "Host key verification failed".

```bash
gh variable set APP_DEPLOY_SERVER -R <owner>/<repo> --body "deployer@<host>"
gh secret set APP_DEPLOY_SSH_KEY -R <owner>/<repo> < <private key file>
gh variable set SSH_KNOWN_HOSTS -R <owner>/<repo> --body "<host> <key type> <key>"
```

On a paid GitHub plan they can be set once as organization secret and variables instead, limited to
private repositories. On GitHub Free, private repositories can't use organization secrets or variables.

## What it does

1. Checks the inputs: only plain project names and tags reach the server's shell.
2. With an empty tag: logs in to ghcr.io, and unless the image exists, checks out the code and builds and
   pushes it (with the GitHub Actions build cache).
3. Writes the key and the known hosts to a temporary directory, runs
   `ssh <server> sudo /usr/local/sbin/app-deploy <project> <tag>`, and deletes the directory. If the
   deploy fails, the reason (app-deploy's last `app-deploy: …` line, or the SSH error) is also shown as an
   error on the run's summary page.

## Releases

Projects use the `v2` tag (`v1` only deployed, without building). After a change that keeps the inputs
compatible, tag the release (`v2.0.1`…) and move `v2` to it:

```bash
git tag v2.0.1 && git tag -f v2 && git push origin v2.0.1 && git push -f origin v2
```
