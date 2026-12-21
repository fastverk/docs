# Where it runs

fastverk runs on a Kubernetes cluster in your own AWS account, or hosted by us.

Installation steps are not documented here yet. During a pilot the build
service, the merge check and the agent controls are deployed into your cluster
with you, in the first two weeks.

## In your AWS account

The server side installs from a CloudFormation stack that brings up the cluster,
its nodes, TLS and DNS, and is reached at your own domain.

## How machines authenticate

There are no long-lived keys. CI exchanges its own OIDC token for a short-lived
fastverk credential: a workload-identity broker verifies the GitHub Actions
token and issues a scoped token. It is the machine counterpart of the
interactive login.

## What leaves your network

Two things, by design:

- model calls go to Amazon Bedrock, through your account;
- a grounding tool queries Wikidata.

Builds, registry reads and the merge check stay inside.

## On your machine

The desktop app for macOS is published from
[`fastverk/desktop`](https://github.com/fastverk/desktop/releases). Releases are
numbered `0.0.x`; treat it as a pre-release.
