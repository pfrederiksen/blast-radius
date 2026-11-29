![blast-radius](docs/images/header.png)

# blast-radius

[![CI](https://github.com/pfrederiksen/blast-radius/actions/workflows/pr.yml/badge.svg)](https://github.com/pfrederiksen/blast-radius/actions/workflows/pr.yml)
[![Go Report Card](https://goreportcard.com/badge/github.com/pfrederiksen/blast-radius)](https://goreportcard.com/report/github.com/pfrederiksen/blast-radius)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

Local-first AWS dependency graph CLI to understand blast radius before changes.

## Overview

`blast-radius` is a command-line tool that, given an AWS resource identifier (ARN, ID, or name), discovers related dependencies and produces a dependency graph. It runs entirely on your machine using the standard AWS credential chain—no backend required—so operators can answer **"What will break if I touch this?"** before changing load balancers, ECS services, Lambda functions, or RDS databases.

## Features

- **Local-first**: No backend required; uses your existing AWS credentials
- **Multi-resource support**: ALB/NLB, ECS services, Lambda functions, RDS instances/clusters, and related resources they reference
- **Flexible output formats**: Human-friendly tree view (default), Graphviz DOT, or JSON
- **Permission-resilient**: Missing permissions are logged as warnings; discovery continues with available data
- **Depth and size control**: Configure traversal depth (`--depth`) and a hard cap on discovered nodes (`--max-nodes`)
- **AWS SSO friendly**: Uses the default AWS SDK credential chain (profiles, env vars, SSO, instance roles, and more)
- **Experimental heuristics**: Optional `--heuristics` hooks for speculative upstream discovery

## Installation

### Homebrew (macOS/Linux)

```bash
brew install pfrederiksen/tap/blast-radius
```

The Formula is published to the [`pfrederiksen/homebrew-tap`](https://github.com/pfrederiksen/homebrew-tap) repository by the release workflow (GoReleaser).

### Go Install

Requires Go 1.23+ (see `go.mod`).

```bash
go install github.com/pfrederiksen/blast-radius@latest
```

Pin a release tag if you prefer:

```bash
go install github.com/pfrederiksen/blast-radius@v0.1.0
```

Ensure `$(go env GOPATH)/bin` is on your `PATH`.

### Binary Download

Download pre-built archives from the [releases page](https://github.com/pfrederiksen/blast-radius/releases).

Release artifacts (via GoReleaser) cover:

| OS      | Architectures   | Archive   |
|---------|-----------------|-----------|
| Linux   | amd64, arm64    | `.tar.gz` |
| macOS   | amd64, arm64    | `.tar.gz` |
| Windows | amd64, arm64    | `.zip`    |

Each archive includes the `blast-radius` binary, `LICENSE`, and `README.md`. Verify downloads with `checksums.txt` from the same release.

## Quick Start

```bash
# Analyze an ALB by ARN (recommended for tree output)
blast-radius arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/app/my-alb/1234567890abcdef

# Analyze an ECS service by ARN
blast-radius arn:aws:ecs:us-east-1:123456789012:service/my-cluster/my-service

# Resolve by friendly name / cluster/service (JSON or DOT are reliable with name lookups)
blast-radius my-load-balancer --profile prod --region us-west-2 --format json
blast-radius my-cluster/my-service --format dot

# Output as Graphviz DOT for visualization
blast-radius arn:aws:lambda:us-east-1:123456789012:function:my-function --format dot

# Control traversal depth and node budget
blast-radius arn:aws:rds:us-east-1:123456789012:db:my-rds-instance --depth 3 --max-nodes 100

# Enable experimental RDS endpoint heuristic hook
blast-radius arn:aws:rds:us-east-1:123456789012:db:my-rds --heuristics rds-endpoint

# Enable debug logging (structured logs on stderr)
blast-radius arn:aws:lambda:us-east-1:123456789012:function:my-function --debug
```

## Usage

```
Usage:
  blast-radius [resource-identifier] [flags]

Flags:
      --debug                Enable debug logging
      --depth int            Maximum traversal depth (default 2)
      --format string        Output format: tree, dot, json (default "tree")
  -h, --help                 help for blast-radius
      --heuristics strings   Enable heuristics: env-arn, rds-endpoint
      --max-nodes int        Maximum nodes to discover (default 250)
      --profile string       AWS profile to use
      --region string        AWS region (default: from config/environment)
```

Exactly one positional argument is required: the resource identifier (ARN, name, or `cluster/service` for ECS).

### Identifier resolution order

When the argument is not an ARN, discovery tries resolvers in this order:

1. Load balancer name (`DescribeLoadBalancers`, match by name)
2. ECS `cluster/service` (only when the string contains `/`)
3. Lambda function name
4. RDS DB instance identifier
5. RDS DB cluster identifier

ARN parsing supports:

| Service | Resource form | Example |
|---------|---------------|---------|
| `elasticloadbalancing` | load balancer | `arn:aws:elasticloadbalancing:region:account:loadbalancer/app/name/id` |
| `ecs` | `service/...` | `arn:aws:ecs:region:account:service/cluster/service` |
| `lambda` | `function:...` | `arn:aws:lambda:region:account:function:name` |
| `rds` | `db:...` or `cluster:...` | `arn:aws:rds:region:account:db:name` |

## Configuration

There is no project-specific config file. Behavior is controlled by CLI flags and the AWS SDK default credential/config chain.

### CLI flags

| Flag | Default | Description |
|------|---------|-------------|
| `--profile` | _(empty)_ | Shared config/credentials profile (`config.WithSharedConfigProfile`) |
| `--region` | _(SDK default)_ | Region override; otherwise from profile/env/`~/.aws/config` |
| `--depth` | `2` | Maximum BFS traversal depth from the start resource |
| `--max-nodes` | `250` | Stop discovering new nodes once this many are in the graph |
| `--format` | `tree` | `tree`, `dot`, or `json` |
| `--heuristics` | _(none)_ | Comma-separated or repeated experimental heuristic names |
| `--debug` | `false` | `slog` debug level on stderr (info by default) |

### Heuristics

`--heuristics` accepts the values advertised by `--help`: `env-arn` and `rds-endpoint`.

| Value | Status |
|-------|--------|
| `rds-endpoint` | Wired for RDS instances/clusters: when enabled, calls an upstream discovery hook that currently logs a placeholder and returns no neighbors (not fully implemented yet) |
| `env-arn` | Listed in the flag help text; no discovery path currently checks this name |

### AWS credentials and environment

`blast-radius` loads config via `config.LoadDefaultConfig` from AWS SDK for Go v2. Typical inputs (standard SDK behavior):

| Source | Examples |
|--------|----------|
| Flags | `--profile`, `--region` |
| Environment | `AWS_PROFILE`, `AWS_REGION` / `AWS_DEFAULT_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, SSO-related vars |
| Shared files | `~/.aws/credentials`, `~/.aws/config` |
| Runtime | IAM roles (EC2/ECS/Lambda), AWS SSO sessions |

The tool itself does not define custom environment variables beyond what the AWS SDK honors.

## Output and exit codes

### Formats

**Tree (default)** — levels from a BFS starting at the identifier you passed. Each line shows `Type: Name` and the first incoming relation type in brackets when present. Node `Metadata` keys are printed underneath. Ends with `Summary: N nodes, M edges`.

Tree rendering looks up the start node by the **exact** identifier string you provided. Node IDs in the graph are typically ARNs, so **ARN inputs are the reliable choice for `--format tree`**. Name-based lookups still discover the graph; use `--format json` or `--format dot` with those identifiers.

**DOT** — Graphviz digraph (`rankdir=LR`, rounded boxes). Heuristic edges are dashed and labeled with `(heuristic)`.

**JSON** — indented object:

```json
{
  "nodes": [
    {
      "id": "...",
      "type": "LoadBalancer",
      "arn": "...",
      "name": "...",
      "region": "...",
      "account": "...",
      "tags": {},
      "metadata": {}
    }
  ],
  "edges": [
    {
      "from": "...",
      "to": "...",
      "relationType": "has-listener",
      "evidence": {
        "apiCall": "DescribeListeners",
        "fields": {},
        "heuristic": false
      }
    }
  ]
}
```

Logs (info/debug/warnings) go to **stderr**; graph output goes to **stdout**, so piping works cleanly.

### Exit codes

| Code | Meaning |
|------|---------|
| `0` | Success (including early stop when `--max-nodes` is reached; a warning is logged) |
| `1` | Failure (invalid args/flags, AWS config error, discovery identification failure, unknown `--format`, or tree start node not found) |

Partial permission failures during neighbor expansion are logged as warnings and do **not** by themselves fail the process.

## Supported Resources

### Application/Network Load Balancers (ALB/NLB)

**Status: Fully implemented**

- Listeners and listener rules
- Target groups and registered targets (EC2 instances as `EC2Instance`, IP targets as `IPTarget`, Lambda functions)
- Security groups and subnets from the load balancer configuration
- Upstream Route 53 alias records (hosted zones scanned for alias targets matching the LB DNS name)
- Target health fields recorded in edge evidence

**Resolution methods:**

- By ARN: `arn:aws:elasticloadbalancing:region:account:loadbalancer/app/name/id`
- By name: `my-load-balancer`

### ECS Services

**Status: Fully implemented**

- Task definitions with container information
- Load balancers and target groups (bidirectional with ALB discovery)
- IAM roles (task role, execution role) as graph nodes from ARNs (no IAM API calls)
- Security groups and VPC/subnets (from awsvpc network configuration)
- Application Auto Scaling policies (target tracking, step scaling)
- Cluster membership

**Resolution methods:**

- By ARN: `arn:aws:ecs:region:account:service/cluster-name/service-name`
- By cluster/service: `cluster-name/service-name`

### Lambda Functions

**Status: Fully implemented**

- IAM execution role (node from role ARN)
- Event source mappings (SQS, DynamoDB streams, Kinesis streams, Kafka)
- Event source mapping destinations (OnFailure)
- Function event invoke config destinations (OnSuccess, OnFailure)
- Dead letter queue configuration
- VPC configuration (security groups, subnets)
- Function metadata (runtime, handler, memory, timeout, layers, environment variable **count** only)

**Resolution methods:**

- By ARN: `arn:aws:lambda:region:account:function:function-name`
- By name: `function-name`

### RDS Instances/Clusters

**Status: Fully implemented** (upstream heuristics experimental)

- DB instances and Aurora clusters
- Subnet groups and individual subnets from DB configuration
- Security groups with status
- Parameter groups (instance and cluster-level)
- Cluster membership (instances ↔ clusters)
- Instance/cluster metadata (engine, version, storage, multi-AZ, endpoints)
- Experimental upstream hook via `--heuristics rds-endpoint` (placeholder; does not yet enumerate callers)

**Resolution methods:**

- Instance by identifier: `my-database-instance`
- Cluster by identifier: `my-aurora-cluster`
- By ARN: `arn:aws:rds:region:account:db:instance-name`
- By ARN: `arn:aws:rds:region:account:cluster:cluster-name`

## Architecture

`blast-radius` uses a breadth-first traversal to discover dependencies:

1. **Resource identification**: Parses input (ARN or name) and determines resource type
2. **Graph building**: Uses AWS SDK v2 clients to query related resources
3. **BFS traversal**: Expands outward from the starting resource up to `--depth`, stopping early at `--max-nodes`
4. **Output formatting**: Renders the dependency graph as tree, DOT, or JSON

Each node in the graph contains:

- ID, type, ARN, name
- Region and account
- Tags and metadata

Each edge contains:

- Source and target node IDs
- Relationship type (for example `has-listener`, `forwards-to`, `uses-security-group`, `triggers`)
- Evidence (API call, key fields, optional `heuristic` flag)

### Discovery implementation

**ALB/NLB discovery:**

- Resolves load balancers by name or ARN
- Discovers listeners via `DescribeListeners` (paginated)
- Discovers listener rules via `DescribeRules` (paginated)
- Discovers target groups via `DescribeTargetGroups`
- Discovers target health and registered targets via `DescribeTargetHealth`
- Maps targets to `EC2Instance`, `IPTarget`, or `Lambda` based on target type
- Discovers security groups and subnets from load balancer configuration
- Discovers upstream Route 53 alias records by:
  - Listing hosted zones via `ListHostedZones` (paginated)
  - Searching each zone via `ListResourceRecordSets` (paginated)
  - Matching alias target DNS names to the load balancer DNS name

**Permission requirements:**

- `elasticloadbalancing:DescribeLoadBalancers`
- `elasticloadbalancing:DescribeListeners`
- `elasticloadbalancing:DescribeRules`
- `elasticloadbalancing:DescribeTargetGroups`
- `elasticloadbalancing:DescribeTargetHealth`
- `route53:ListHostedZones`
- `route53:ListResourceRecordSets`

**ECS service discovery:**

- Resolves services by ARN or `cluster/service` via `DescribeServices`
- Discovers task definitions via `DescribeTaskDefinition`
- Extracts container definitions with CPU/memory allocation
- Discovers IAM roles (task role and execution role) from the task definition
- Discovers security groups and subnets from awsvpc network configuration
- Links to target groups (bidirectional with ALB discovery)
- Discovers Application Auto Scaling via `DescribeScalableTargets` and `DescribeScalingPolicies`
- Discovers cluster membership

**Permission requirements:**

- `ecs:DescribeServices`
- `ecs:DescribeTaskDefinition`
- `application-autoscaling:DescribeScalableTargets`
- `application-autoscaling:DescribeScalingPolicies`

**Lambda function discovery:**

- Resolves functions by name or ARN via `GetFunction`
- Discovers IAM execution role from function configuration
- Discovers VPC configuration (security groups and subnets) when present
- Discovers dead letter queue (DLQ) from function configuration
- Discovers event source mappings via `ListEventSourceMappings` (paginated):
  - Identifies source type from ARN (SQS, DynamoDB, Kinesis, Kafka)
  - Tracks mapping state and batch size
  - Discovers OnFailure destinations for event source mappings
- Discovers function event invoke config via `GetFunctionEventInvokeConfig`:
  - OnSuccess / OnFailure destinations (SNS, SQS, Lambda, EventBridge, and similar ARNs)
- Extracts metadata: runtime, handler, memory, timeout, code size, layers

**Permission requirements:**

- `lambda:GetFunction`
- `lambda:ListEventSourceMappings`
- `lambda:GetFunctionEventInvokeConfig`

**RDS instance/cluster discovery:**

- Resolves instances via `DescribeDBInstances`
- Resolves clusters via `DescribeDBClusters`
- Discovers subnet groups, security groups, and parameter groups from DB configuration
- Discovers cluster membership bidirectionally
- Extracts metadata including endpoints (and reader endpoint for clusters)
- With `--heuristics rds-endpoint`, invokes the experimental upstream hook (currently a no-op placeholder)

**Permission requirements:**

- `rds:DescribeDBInstances`
- `rds:DescribeDBClusters`

Missing permissions are logged as warnings; discovery continues with available data.

## Examples

### Real-world scenarios

#### 1. Understanding load balancer impact

```bash
# Analyze by ARN with increased depth
blast-radius arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/app/my-alb/abc123 --depth 3

# Name lookup with machine-readable output
blast-radius my-production-alb --format json

# Visualization
blast-radius arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/app/my-alb/abc123 --format dot | dot -Tpng -o alb-dependencies.png
```

**Example tree output** (illustrative; fields vary by account):

```
[Level 0] Root
└─ LoadBalancer: my-production-alb
   type: application
   scheme: internet-facing
   dnsName: my-production-alb-123456789.us-east-1.elb.amazonaws.com

[Level 1] Direct Dependencies
├─ Listener: HTTPS:443 [has-listener]
├─ Listener: HTTP:80 [has-listener]
├─ SecurityGroup: sg-abc123 [uses-security-group]
└─ Subnet: subnet-1a2b3c4d [uses-subnet]

[Level 2] Transitive Dependencies
├─ TargetGroup: api-tg-blue [forwards-to]
├─ Route53Record: api.example.com
└─ EC2Instance: i-0a1b2c3d [routes-to-target]
   port: 8080

Summary: 12 nodes, 11 edges
```

Route 53 alias edges are stored as record → load balancer (`aliases-to`), so the tree’s incoming-edge label may be blank for those record nodes even though the relationship is in the graph (visible in DOT/JSON).

#### 2. ECS service dependency analysis

```bash
# Prefer ARN for tree output
blast-radius arn:aws:ecs:us-east-1:123456789012:service/prod-cluster/api-service

# cluster/service form with JSON
blast-radius prod-cluster/api-service --region us-west-2 --profile production --format json
```

**Example tree output:**

```
[Level 0] Root
└─ ECSService: api-service
   cluster: prod-cluster
   desiredCount: 4
   runningCount: 4

[Level 1] Direct Dependencies
├─ ECSCluster: prod-cluster [runs-in]
├─ ECSTaskDefinition: api-service:42 [uses-task-definition]
├─ IAMRole: api-service-task-role [uses-task-role]
├─ IAMRole: ecs-task-execution-role [uses-execution-role]
├─ TargetGroup: api-tg-blue [registers-with]
├─ SecurityGroup: sg-xyz789 [uses-security-group]
├─ Subnet: subnet-1a2b3c4d [runs-in-subnet]
└─ ScalingPolicy: target-tracking-cpu [has-scaling-policy]

Summary: 10 nodes, 9 edges
```

#### 3. Lambda function analysis

```bash
blast-radius arn:aws:lambda:us-east-1:123456789012:function:my-data-processor --depth 2

# By name into JSON for automation
blast-radius my-data-processor --format json
```

**Example tree output:**

```
[Level 0] Root
└─ Lambda: my-data-processor
   runtime: python3.11
   memorySize: 512
   timeout: 30

[Level 1] Direct Dependencies
├─ IAMRole: lambda-execution-role [uses-execution-role]
├─ SQSQueue: data-ingestion-queue [triggers]
├─ EventDestination: dead-letter-queue [sends-failures-to]
├─ SecurityGroup: sg-def456 [uses-security-group]
└─ Subnet: subnet-9i0j1k2l [runs-in-subnet]

Summary: 6 nodes, 5 edges
```

#### 4. RDS database impact assessment

```bash
blast-radius arn:aws:rds:us-east-1:123456789012:db:my-production-db

# Aurora cluster with experimental heuristic flag
blast-radius arn:aws:rds:us-east-1:123456789012:cluster:my-aurora-cluster --heuristics rds-endpoint
```

**Example tree output:**

```
[Level 0] Root
└─ RDSInstance: my-production-db
   engine: postgres
   engineVersion: 14.7
   instanceClass: db.r5.xlarge
   multiAZ: true
   endpoint: my-production-db.abc.us-east-1.rds.amazonaws.com

[Level 1] Direct Dependencies
├─ DBSubnetGroup: prod-db-subnet-group [uses-subnet-group]
├─ SecurityGroup: sg-rds123 [uses-security-group]
├─ DBParameterGroup: postgres14-custom [uses-parameter-group]
└─ RDSCluster: my-aurora-cluster [contains]

Summary: 8 nodes, 7 edges
```

#### 5. Analyzing Aurora clusters

```bash
blast-radius arn:aws:rds:us-east-1:123456789012:cluster:my-aurora-cluster --depth 2
```

**Example tree output:**

```
[Level 0] Root
└─ RDSCluster: my-aurora-cluster
   engine: aurora-postgresql
   endpoint: cluster-endpoint.us-east-1.rds.amazonaws.com
   readerEndpoint: cluster-ro-endpoint.us-east-1.rds.amazonaws.com

[Level 1] Direct Dependencies
├─ RDSInstance: my-aurora-cluster-instance-1 [contains]
   isClusterWriter: true
├─ RDSInstance: my-aurora-cluster-instance-2 [contains]
   isClusterWriter: false
├─ DBSubnetGroup: aurora-subnet-group [uses-subnet-group]
├─ SecurityGroup: sg-aurora123 [uses-security-group]
└─ DBClusterParameterGroup: aurora-pg14-custom [uses-parameter-group]

Summary: 9 nodes, 8 edges
```

### Output formats

#### Tree (default)

```bash
blast-radius arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/app/my-alb/abc123
```

Best for: quick terminal analysis of dependency levels from an ARN.

#### DOT — Graphviz visualization

```bash
blast-radius arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/app/my-alb/abc123 --format dot | dot -Tpng -o graph.png
blast-radius arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/app/my-alb/abc123 --format dot | dot -Tsvg -o graph.svg
blast-radius arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/app/my-alb/abc123 --format dot | dot -Tpdf -o graph.pdf
```

Best for: documentation, presentations, visual analysis. Requires [Graphviz](https://graphviz.org/) (`dot`) installed separately.

#### JSON — machine-readable

```bash
blast-radius arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/app/my-alb/abc123 --format json

# Filter specific resource types
blast-radius my-alb --format json | jq '.nodes[] | select(.type == "ECSService")'

# Extract security group names/IDs
blast-radius my-resource --format json | jq '.nodes[] | select(.type == "SecurityGroup") | .name'

# Nodes in a region
blast-radius my-resource --format json | jq '.nodes[] | select(.region == "us-east-1")'

# Count by type
blast-radius my-resource --format json | jq '.nodes | group_by(.type) | map({type: .[0].type, count: length})'

# Edges discovered via heuristics (when implemented)
blast-radius my-rds --format json --heuristics rds-endpoint | jq '.edges[] | select(.evidence.heuristic == true)'
```

Best for: automation, CI/CD, custom processing. Name-based identifiers work well with JSON because rendering does not need the start ID to match a node ID.

### Common workflows

#### Pre-deployment safety check

```bash
#!/bin/bash
# Check whether tagged production resources appear in the blast radius

RESOURCE=$1
MAX_NODES=100

echo "Analyzing blast radius for: $RESOURCE"
blast-radius "$RESOURCE" --max-nodes "$MAX_NODES" --format json > blast-radius.json

PROD_COUNT=$(jq '[.nodes[] | select(.tags.Environment == "production")] | length' blast-radius.json)

if [ "$PROD_COUNT" -gt 0 ]; then
    echo "WARNING: $PROD_COUNT production-tagged resources are in the graph."
    echo "Manual approval required."
    exit 1
fi
```

Note: tags are populated when the discovery path loads them (for example ECS services via `DescribeServices` with tags). Many other node types currently leave `tags` empty.

#### Document infrastructure dependencies

```bash
#!/bin/bash
# Generate DOT/PNG docs for critical services (use ARNs or JSON/DOT-friendly identifiers)

SERVICES=(
  "arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/app/my-alb/abc123"
  "arn:aws:ecs:us-east-1:123456789012:service/prod-cluster/api-service"
)

for service in "${SERVICES[@]}"; do
    safe_name=$(echo "$service" | tr '/:' '__')
    echo "Documenting: $service"
    blast-radius "$service" --format dot | dot -Tpng -o "docs/${safe_name}-dependencies.png"
    blast-radius "$service" > "docs/${safe_name}-dependencies.txt"
done
```

#### Multi-region analysis

```bash
#!/bin/bash
RESOURCE="my-service"
REGIONS=("us-east-1" "us-west-2" "eu-west-1")

for region in "${REGIONS[@]}"; do
    echo "=== $region ==="
    blast-radius "$RESOURCE" --region "$region" --profile prod --format json
    echo ""
done
```

## Development

### Prerequisites

- Go 1.23+ (module version in `go.mod`)
- AWS credentials configured for integration-style manual runs (unit tests do not require live AWS)
- Optional: [golangci-lint](https://golangci-lint.run/), [Graphviz](https://graphviz.org/) for DOT rendering locally

### Build

```bash
go build -o blast-radius .
```

### Test

```bash
go test ./...
```

Race detector and coverage (matches CI):

```bash
go test -race -coverprofile=coverage.txt -covermode=atomic ./...
go tool cover -html=coverage.txt
```

### Lint

Configuration lives in `.golangci.yml`.

```bash
golangci-lint run
```

### Project layout

```
cmd/                 # Cobra CLI (root command and flags)
internal/awsx/       # AWS config + service clients
internal/discover/   # Resource resolvers and dependency expansion
internal/graph/      # Thread-safe graph + BFS helpers
internal/output/     # tree, DOT, and JSON renderers
main.go              # Entrypoint
```

### CI/CD

GitHub Actions workflows:

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| [`.github/workflows/pr.yml`](.github/workflows/pr.yml) | Pushes and pull requests to `main` | `go test` (race + coverage), `golangci-lint`, `go build`, `--help` smoke check |
| [`.github/workflows/release.yml`](.github/workflows/release.yml) | Tags matching `v*` | GoReleaser: multi-platform binaries, GitHub Release, Homebrew tap update |

Dependabot (`.github/dependabot.yml`) updates Go modules and GitHub Actions weekly.

### Release process

Releases are driven by annotated tags and [`.goreleaser.yml`](.goreleaser.yml):

```bash
git tag -a v0.1.1 -m "Release v0.1.1"
git push origin v0.1.1
```

GoReleaser builds Linux/macOS/Windows (amd64 and arm64), uploads archives and checksums, generates changelog notes (with conventional-commit filters), and updates `pfrederiksen/homebrew-tap` Formula `blast-radius` when `HOMEBREW_TAP_GITHUB_TOKEN` is available in the workflow environment.

See [CHANGELOG.md](CHANGELOG.md) for released notes.

## Contributing

Contributions welcome! Please open an issue or submit a pull request. Keep changes focused, add tests where practical, and ensure `go test ./...` and `golangci-lint run` pass before requesting review.

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for details.

Copyright 2026 blast-radius contributors

## Acknowledgments

Built with:

- [AWS SDK for Go v2](https://github.com/aws/aws-sdk-go-v2)
- [Cobra](https://github.com/spf13/cobra)
