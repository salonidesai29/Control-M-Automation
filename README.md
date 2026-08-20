# Control-M Job Automation via GitHub Actions

Deploy Control-M jobs by pushing a file to GitHub — no manual clicking in the
Control-M client.

## How it works (plain language)

```
  You edit a job file        GitHub runs the workflow        Job appears
  (jobs/simple-job.json)  ->  (sends it to Control-M's API) -> in Control-M
```

- `jobs/*.json`  = the job definitions (what the job is)
- `.github/workflows/controlm-auto-deploy.yml` = the automation (sends it to Control-M)

## What you need

- A GitHub repo (done)
- Control-M API endpoint, username, password
- A machine that can reach the Control-M server (see "The network requirement")

## The network requirement (important)

The workflow talks to your Control-M server (e.g. `m0988`), which lives inside
the company network. The workflow must run on a machine that can reach it:

- **Self-hosted runner** on a company machine / your laptop **while on VPN**.
- GitHub's cloud runners CANNOT reach an internal server, so `runs-on` is set
  to `self-hosted`.

Quick test: connect to VPN, open `https://m0988:8443/automation-api` in your
browser. If a page loads, a runner on that machine can reach Control-M.

## Setup steps

1. **Add 3 secrets** in GitHub (Settings > Secrets and variables > Actions):
   - `CTM_ENDPOINT` = `https://m0988:8443/automation-api`
   - `CTM_USER` = your Control-M username
   - `CTM_PASSWORD` = your Control-M password

2. **Fill in the job file** `jobs/simple-job.json`:
   - `ControlmServer` = your server name (e.g. `M0988`)
   - `Host` = an agent hostname (copy from an existing job in the client)
   - `RunAs` = the OS user jobs run as (copy from an existing job)

3. **Set up a self-hosted runner** (a machine on VPN / in the network):
   Repo > Settings > Actions > Runners > New self-hosted runner > follow the
   shown commands, then run it so it says "Listening for Jobs".

4. **Push** — or use the "Run workflow" button on the Actions tab.

5. **Watch** the Actions tab. Green = deployed. Open Control-M > Planning to see
   `SimpleFolder` / `HelloJob`.

## No server access yet?

Use **Control-M Workbench** (free BMC sandbox) on your laptop to test the exact
same files locally. Change `ControlmServer` to `workbench` and deploy with the
`ctm` CLI: `ctm build` then `ctm deploy`.
