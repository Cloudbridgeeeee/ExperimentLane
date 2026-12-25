# ExperimentLane: proposed AWS architecture

ExperimentLane is designed on AWS to prepare location-level sales data securely, run reproducible statistical models for each experiment, and keep a full record of every design, check and estimate.

## Request flow

1. POS exports
2. Amazon S3
3. Glue prep
4. Athena checks
5. SageMaker AI
6. Analyst review
7. Bedrock summary

## Services

### Amazon S3

**Role:** Store sales and experiment data

Holds point-of-sale exports, location attributes and experiment designs, encrypted at rest and separated per customer.

### AWS Glue

**Role:** Prepare location data

Cleans and aggregates transaction exports into weekly location-level series with calendar and holiday features.

### Amazon Athena

**Role:** Run assumption checks

Queries prepared data for group balance, pre-period trends and data gaps before any effect model runs.

### Amazon SageMaker AI

**Role:** Matching and effect models

Runs comparison-group matching, difference-in-differences and synthetic control models with reproducible settings for every experiment.

### Amazon Bedrock

**Role:** Explain results

Drafts plain-language summaries of estimates, intervals and caveats from reviewed results, always edited by an analyst.

## Principles

- **Uncertainty is the result**. Every estimate is reported with its interval.
- **Checks before claims**. Failed assumptions are shown before any effect.
- **Reproducible**. Every design, method and setting is recorded.

## Safeguards

- **Analysts sign off**. ExperimentLane estimates. An analyst reviews every result before it is shared.
- **Caveats always shown**. Failed checks and wide intervals are stated plainly, never hidden.
- **No result shopping**. Designs are fixed before data arrives, so methods cannot be swapped to find a better number.
- **Secure sales data**. Encrypted storage, per-customer separation and full access logs.

## MVP scope

We start by re-analysing two promotions you have already run, then design and measure one new test with your team. You see how the honest estimates compare with the original reports.

- Sales history upload
- Comparison group design
- Six assumption checks
- Effect estimates with intervals
- Plain-language summaries
