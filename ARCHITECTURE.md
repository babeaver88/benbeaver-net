# Systems & Sites Architecture

This document maps how local development, source control, cloud hosting, DNS, and HTTPS routing work together for **benbeaver.net**.

## Architecture Diagram

```mermaid
flowchart LR
    subgraph Local["Local Machine (~/coding/benbeaver-net)"]
        Files["index.html\npalette-lab.html\nREADME.md"]
    end

    subgraph GitHub["GitHub"]
        Repo["benbeaver-net repo\n(source & docs)"]
    end

    subgraph GCP["Google Cloud Platform\n(project-abcc9f13-931c-43b5-a5d)"]
        GCS["Cloud Storage Bucket\ngs://www.benbeaver.net\n(HTTP origin)"]
    end

    subgraph CF["Cloudflare (Free Plan)"]
        Apex["benbeaver.net\nA @ → 192.0.2.1 (Proxied)\n301 Redirect Rule"]
        WWW["www.benbeaver.net\nCNAME → c.storage.googleapis.com\nFlexible SSL + Always Use HTTPS"]
    end

    Visitor["Visitor Browser\n(HTTPS)"]

    Files -- "git push / gh" --> Repo
    Files -- "gcloud storage cp" --> GCS
    GCS -- "HTTP" --> WWW
    Apex -- "301 → https://www.benbeaver.net" --> WWW
    WWW -- "HTTPS" --> Visitor
    Apex -. "HTTPS" .-> Visitor
```

## Component Summary

| Layer | Service | Purpose |
| :--- | :--- | :--- |
| **Local Workspace** | `~/coding/benbeaver-net/` | Authoring static HTML, docs, and Git commits |
| **Source Control** | GitHub (`benbeaver-net`) | Version history, backup, and documentation |
| **Static Origin** | Google Cloud Storage (`gs://www.benbeaver.net`) | Stores and serves `index.html` and `palette-lab.html` over HTTP |
| **DNS & Edge** | Cloudflare (Free) | Terminates HTTPS (`Flexible`), enforces `Always Use HTTPS`, and redirects apex `benbeaver.net` → `https://www.benbeaver.net` |
| **Email Routing** | Cloudflare Email Routing | Forwards domain email (`ben@benbeaver.net`) → `babeaver88@gmail.com` |

## Current Status & Open Issues

- **HTTPS / Redirect Pending**: `dig` is still returning `c.storage.googleapis.com` instead of Cloudflare proxy IPs, so the HTTPS certificate and apex redirect are not active yet (nameserver propagation or proxy settings may still be settling).
