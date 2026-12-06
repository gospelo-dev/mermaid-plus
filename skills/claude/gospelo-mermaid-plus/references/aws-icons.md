# AWS architecture icons

How to write, theme and render Mermaid diagrams with the official AWS
Architecture Icons. Everything an agent needs is in this file; the rendered
PNGs of the same diagrams are in the repository's
`docs/examples/aws-architecture.md`.

## 1. Get the icon package

The AWS icons are not bundled. Download the Architecture Icons asset
package (`Icon-package_*.zip`) from
<https://aws.amazon.com/architecture/icons/>.

The icons are AWS artwork: **never commit or publish the zip**. Publish only
the rendered diagrams (PNG). Keep the zip outside the repository, or
gitignore it. If no zip is available, ask the user for its path — the
render cannot run without it.

## 2. Find the icon names

List the names you can use. Run it from the skill folder (where
`@gospelo/mermaid-arch` is installed):

```bash
cd <skill-path> && npx mermaid-arch build-iconpack /path/to/Icon-package_*.zip --list
```

A file name becomes an icon name by dropping `Arch_`, the `Amazon-` /
`AWS-` prefix and the size, and lowercasing:

| File in the zip | Icon name |
|---|---|
| `Arch_Amazon-API-Gateway_48.svg` | `aws:api-gateway` |
| `Arch_AWS-Lambda_48.svg` | `aws:lambda` |
| `Arch_Amazon-Simple-Storage-Service_48.svg` | `aws:simple-storage-service` |

Always check names against `--list` rather than guessing: S3 is
`simple-storage-service`, SQS is `simple-queue-service`, an ALB is
`elastic-load-balancing`. A misspelled name stops the render with an
`unknown-icon` error that suggests close matches.

Commonly used names (verify with `--list`; they depend on the package
version): `route-53`, `cloudfront`, `waf`, `elastic-load-balancing`,
`fargate`, `elastic-container-service`, `ec2`, `lambda`, `api-gateway`,
`aurora`, `rds`, `dynamodb`, `simple-storage-service`,
`simple-queue-service`, `simple-notification-service`, `eventbridge`,
`cloudwatch`, `cognito`, `virtual-private-cloud`.

## 3. Write the icons

| Diagram | Form |
|---|---|
| `flowchart` | `id@{ icon: "aws:lambda", form: "square", label: "Worker", pos: "b" }` |
| `architecture-beta` | `service id(aws:lambda)[Worker]`, `group id(aws:virtual-private-cloud)[VPC]` |

- In flowcharts, use `form: "square"` (the icon artwork is square) and
  `pos: "b"` (label below the icon).
- Non-AWS nodes (users, external systems) stay ordinary nodes; `fa:fa-*`
  icons work in their labels, e.g. `user(["fa:fa-user User"])`.
- In `architecture-beta`, groups and services take `aws:` icons only — the
  built-in `(cloud)`, `(server)`, `(database)`, ... icons are not available.

## 4. Theme, then render

```bash
CLI=<skill-path>/src/cli/main.ts
ZIP=/path/to/Icon-package_*.zip

# 1. Theme: the prompt adds the icon-node rules and each icon's AWS category color
node $CLI apply-theme docs/architecture.md --icons-zip $ZIP > /tmp/theme-prompt.md
#    -> apply the prompt, replace each mermaid block with the themed version

# 2. Render to PNG; the zip is required whenever a block uses aws: icons
node $CLI mermaid2png docs/architecture.md --icons-zip $ZIP --background white
```

`--background white` keeps the labels readable in GitHub's dark mode (the
default PNG background is transparent).

Theming rules for icon diagrams (the `apply-theme` prompt repeats them):

- Never recolor the AWS icon artwork. A `classDef` may cover icon nodes, but
  their `fill` must be unset or very light; `stroke` has no effect on them.
- A flowchart with `aws:` icon nodes uses **white** nodes
  (`#FFFFFF` / `#666666` / `#2C2C2C`) for its non-icon nodes, not the
  periwinkle default.
- Every subgraph gets the group style: `fill:none`, light dashed border.
- Every flowchart sets `edgeLabelBackground: '#FFFFFF'` in its front matter.
- A flowchart with a dashed `linkStyle` sets `elk.lineHops: false` in its
  front matter (otherwise a dashed link that crosses another is drawn
  solid; see `color-scheme.md`).
- `architecture-beta` blocks are returned unchanged.

## 5. Complete example: flowchart

A web app behind CloudFront, with background jobs. Solid links for requests
and jobs, dashed for protection and logging.

```mermaid
---
config:
  themeVariables:
    edgeLabelBackground: '#FFFFFF'
  elk:
    lineHops: false
---
flowchart LR
    user(["fa:fa-user User"])

    subgraph edge[Edge]
        dns@{ icon: "aws:route-53", form: "square", label: "Route 53", pos: "b" }
        cdn@{ icon: "aws:cloudfront", form: "square", label: "CloudFront", pos: "b" }
        waf@{ icon: "aws:waf", form: "square", label: "WAF", pos: "b" }
    end

    subgraph vpc[VPC]
        alb@{ icon: "aws:elastic-load-balancing", form: "square", label: "Load balancer", pos: "b" }
        app@{ icon: "aws:fargate", form: "square", label: "Web app (ECS on Fargate)", pos: "b" }
        db@{ icon: "aws:aurora", form: "square", label: "Aurora", pos: "b" }
    end

    assets@{ icon: "aws:simple-storage-service", form: "square", label: "Static assets", pos: "b" }

    subgraph jobs[Background jobs]
        queue@{ icon: "aws:simple-queue-service", form: "square", label: "Job queue", pos: "b" }
        worker@{ icon: "aws:lambda", form: "square", label: "Worker", pos: "b" }
    end

    logs@{ icon: "aws:cloudwatch", form: "square", label: "CloudWatch", pos: "b" }

    user --> dns
    dns --> cdn
    waf -.- cdn
    cdn -->|/static/*| assets
    cdn -->|/*| alb
    alb --> app
    app --> db
    app -->|enqueue| queue
    queue --> worker
    worker --> db
    app -.-> logs
    worker -.-> logs

    classDef node fill:#FFFFFF,stroke:#666666,stroke-width:1.5px,color:#2C2C2C
    class user node
    style edge fill:none,stroke:#C7C7F1,stroke-width:2px,stroke-dasharray:8 8,color:#2C2C2C
    style vpc fill:none,stroke:#C7C7F1,stroke-width:2px,stroke-dasharray:8 8,color:#2C2C2C
    style jobs fill:none,stroke:#C7C7F1,stroke-width:2px,stroke-dasharray:8 8,color:#2C2C2C

    %% solid = requests and jobs; dashed = protection and logging
    linkStyle 0,1,3,4,5,6,7,8,9 stroke:#333333,stroke-width:2px
    linkStyle 2,10,11 stroke:#2C2C2C,stroke-width:1.5px,stroke-dasharray:4 4
```

Points to copy:

- Only the non-icon node (`user`) gets `class ... node`; icon nodes keep
  their artwork.
- `linkStyle` indices count links in declaration order from 0 — here link 2
  (`waf -.- cdn`) and links 10–11 (logging) are the dashed ones.

## 6. Complete example: architecture-beta

The same core as Mermaid's architecture diagram:

```mermaid
architecture-beta
    group vpc(aws:virtual-private-cloud)[VPC]

    service cdn(aws:cloudfront)[CloudFront]
    service assets(aws:simple-storage-service)[Static assets]
    service alb(aws:elastic-load-balancing)[Load balancer] in vpc
    service app(aws:fargate)[Web app] in vpc
    service db(aws:aurora)[Aurora] in vpc

    cdn:R --> L:alb
    alb:R --> L:app
    app:R --> L:db
    cdn:L --> R:assets
```

Edges name the side of each end: `a:R --> L:b` leaves `a` on its right and
enters `b` on its left (`T`, `B`, `L`, `R`).

## Errors

- **`icons-zip-missing`** — a block uses `aws:` icons; pass `--icons-zip`.
- **`unknown-icon`** — the name is not in the package; use one of the
  suggested matches or check `--list`.
