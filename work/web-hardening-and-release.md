# Web hardening and release validation

**Defensive security · Release engineering · Software operations**

Building a feature is one part of the job. I’ve also worked on checking what a hosted application actually serves, making changes within the team’s control, and validating that a release contains the right changes.

## Defensive web hardening

I reviewed HTTPS redirects, certificate presentation and browser security headers. I made application-level changes where I could, checked the public responses again, and documented which findings depended on shared hosting rather than application code. That distinction made it clear what we could fix ourselves and what needed a provider response.

## Controlled frontend and backend releases

I used scripted GitHub releases to compare local changes against the shared branch, limit what went into a release, and avoid overwriting a teammate’s work. I checked targeted regressions and a frontend build, then verified the revisions on GitHub. I treated those checks separately from verifying the revisions serving live traffic and from full acceptance testing.

```mermaid
flowchart LR
  A["Compare changes"] --> B["Select release scope"]
  B --> C["Run tests and build"]
  C --> D["Verify published revisions"]
  D --> E["Check hosted behaviour separately"]
```

**What I can bring to a team:** trace a finding to the right layer, make a targeted change, and say exactly what the verification does and does not prove.

No client names, hosts, internal findings, security policy documents or source code are included. This is defensive application and release work, not a penetration-testing or certification claim.

[← Back to Explore my work](https://github.com/ALDanisa1/ALDanisa1#explore-my-work)
