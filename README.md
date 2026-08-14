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

Create a `.env` file with the following content:

```
SKYPILOT_API_ENDPOINT=https://change_me.cloudapp.azure.com
SKYPILOT_API_USER=your_email
SKYPILOT_API_PASSWORD=your_password
HF_TOKEN=hf_xxxxxxxxxxxx
HF_BUCKET=hf://buckets/your_user/your_bucket
```

Note the hugging face token is for syncing outputs to a hugging face bucket. You can create a free account at [huggingface.co](https://huggingface.co/) and generate a token in your account settings.

### Confirm connection with skypilot API server

Note that `pixi run` ensures commands and scripts are run in the correct python virtual environment. You can see these commands or "tasks" in `pixi.toml`:

```
pixi run login
pixi run check
```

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
pixi run sky jobs launch recipes/example.yaml --env-file .envs
```

## Available GPU resources:

**!!! Always start by experimenting with workflows on CPU only instances. GPUS are both expensive and slow to start up !!!**

Currently we only have quotas in AWS us-west-2, us-east-1 and us-east-2. If you want to run on other regions, please request quota increase from the cloud provider:

Generally start with T4 because it's cheap! And move your way up to L40S and H100 if you need more performance.

| | us-west-2 | us-east-1 | us-east-2 |
|---|---|---|---|
| **T4 or L40S on-demand** (any `G` `.xlarge`) | **10** | 2 | 2 |
| **T4 or L40S spot** | **4** | 2 | 2 |
| **H100 on-demand** (`p5.4xlarge`) | **0** ← hole | **4** | **4** |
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
