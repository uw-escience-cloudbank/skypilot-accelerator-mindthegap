# skypilot-accelerator-mindthegap
Repository for mindthegap example workflow

Skypilot is open source and can be used as a single-user client library on your laptop. But you must bring your own cloud account.

We have deployed a skypilot API server requiring miminal local setup. Our pre-deployed server just allows you to use our own [CloudBank](https://www.cloudbank.org) compute resources on AWS.

## Usage

Install [Pixi](https://pixi.prefix.dev/latest/) to manage the python virtual environment.

```
gh repo clone uw-escience-cloudbank/skypilot-accelerator-mindthegap
cd skypilot-accelerator-mindthegap
pixi install
```

### Sign in with GitHub

The server uses **GitHub sign-in**; there are no usernames or passwords. Your
GitHub account must be in the `accelerator-mindthegap` team of the
[uw-escience-cloudbank](https://github.com/uw-escience-cloudbank) organization.
If you got an email invitation to the organization, accept it first.

Note that `pixi run` ensures commands and scripts are run in the correct python
virtual environment. You can see these commands or "tasks" with `pixi task list`.

```
pixi run login
```

This opens a browser. Approve the GitHub prompt the first time. The browser then
shows a token page. If the terminal doesn't finish by itself (browsers often stop
the page from handing the token to the terminal), **don't paste the token at the
prompt**: on macOS it is longer than the terminal's line limit, so Enter does
nothing. Instead press ctrl+c twice, copy the token from the page, and run:

```
pixi run login-paste
```

(On Linux, run `wl-paste | pixi run sky api login -e https://cloudbank-skypilot.westus2.cloudapp.azure.com --no-browser`,
or use `xclip -o -selection clipboard` in place of `wl-paste`.)

Sessions last about a day. Re-run `pixi run login` when one expires.

### Confirm connection with skypilot API server

```
pixi run whoami   # the "User:" line should show your GitHub login
pixi run check    # AWS should be enabled
```

Your jobs run in the workspace `uw-escience-cloudbank--accelerator-mindthegap`
(set in `.sky.yaml`), on CloudBank's AWS account. You don't need AWS credentials
of your own. Launches are limited to the regions in the table below.

### Hugging Face settings (optional)

To save outputs, create a `.env` file (it is gitignored) with:

```
HF_TOKEN=hf_xxxxxxxxxxxx
HF_BUCKET=hf://buckets/your_user/your_bucket
```

Note the hugging face token is for syncing outputs to a hugging face bucket. You can create a free account at [huggingface.co](https://huggingface.co/) and generate a token in your account settings.

### Tearing things down

Use `sky down <cluster>` to remove a cluster (and `sky jobs cancel <id>` for a
managed job). `sky stop` and `sky autostop` are disabled on this server. Keep an
`autostop` block with `down: true` in your task YAML: for `sky launch`, the
server rejects anything longer than 15 idle minutes.

#### Run a simple test job
Here `--` separates the skypilot arguments from the command to run on the cloud VM. The `echo hello` command will be run on a cloud VM:

```
pixi run test
```

## Example workflow

This repository has a single example workflow to help get you started. Be sure to review the skypilot examples for many more settings and options! https://docs.skypilot.ai/en/latest/examples/index.html

Note the example requires a hugging face token to sync outputs to a hugging face bucket. You can create a free account at [huggingface.co](https://huggingface.co/) and generate a token in your account settings.

First run it locally before running on the Cloud:

```
pixi run local-workflow
```

Then run it on the cloud with skypilot:

```
pixi run sky jobs launch recipes/example.yaml --env-file .env
```

## Available GPU resources:

**!!! Always start by experimenting with workflows on CPU only instances. GPUS are both expensive and slow to start up !!!**

Currently we only have quotas in AWS us-west-2, us-east-1 and us-east-2. If you want to run on other regions, please request quota increase from the cloud provider:

Generally start with T4 because it's cheap! And move your way up to L40S and H100 if you need more performance.

| | us-west-2 | us-east-1 | us-east-2 |
|---|---|---|---|
| **T4 or L40S on-demand** (any `G` `.xlarge`) | **10** | 2 | 2 |
| **T4 or L40S spot** | **4** | 2 | 2 |
| **H100 on-demand** (`p5.4xlarge`) | **1** | **4** | **4** |
| **H100 spot** | **1** | **1** | **1** |

Single-GPU Instance Comparison

| Instance | GPU | vCPU | RAM | GPU RAM | Local NVMe | Network Max |
|---|---|---:|---:|---:|---:|---:|
| `g4dn.xlarge` | 1× **T4** | 4 | 16 GB | 16 GB | 125 GB | 3.1 GB/s |
| `g6.xlarge` | 1× **L4** | 4 | 16 GB | 24 GB | 250 GB | 1.25 GB/s |
| `g5.xlarge` | 1× **A10G** | 4 | 16 GB | 24 GB | 250 GB | 1.25 GB/s |
| `g6e.xlarge` | 1× **L40S** | 4 | 32 GB | 48 GB | 250 GB | 2.5 GB/s |
| `p5.4xlarge` | 1× **H100** | 16 | 256 GB | 80 GB | 3800 GB | 12.5 GB/s |


On-demand from the AWS Pricing API, spot from `describe-spot-price-history`
(cheapest us-west-2 AZ), both read 2026-08-13. **On-demand is identical in all
three regions**; spot floats by region, AZ and minute, so treat it as indicative.

| Instance | GPU | On-demand $/hr | Spot $/hr | Spot saving |
|---|---|---:|---:|---:|
| `g4dn.xlarge` | 1× T4 | $0.53 | $0.23 | 57% |
| `g6.xlarge` | 1× L4 | $0.80 | $0.46 | 42% |
| `g5.xlarge` | 1× A10G | $1.01 | $0.49 | 51% |
| `g6e.xlarge` | 1× L40S | $1.86 | $1.72 | **7%** |
| `p5.4xlarge` | 1× H100 | $6.88 | $2.63 | 62% |
