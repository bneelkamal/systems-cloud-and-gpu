# GCP Auto-Scaling & Security Configuration

Production-style web application deployment on **Google Cloud Platform (GCP)** designed for horizontal auto-scaling, least-privilege IAM, and decoupled static asset storage.

## Architecture Overview
- **Compute & Scaling:** GCP Compute Engine Instance Templates + Managed Instance Groups (MIGs) with CPU-based horizontal auto-scaling (scale-out and scale-in verification).
- **Decoupled Storage:** Website artifacts hosted in Cloud Storage and fetched at boot via [`startup-script.sh`](./startup-script.sh), keeping VM instances stateless.
- **Security:** Custom least-privilege IAM roles and VPC firewall rules restricting ingress/egress to required ports.
- **Reliability & Cost Control:** HTTP health checks for automatic instance replacement and bounded MIG max-instance limits.

## Files
- [`index.html`](./index.html) — Static web frontend served by the auto-scaled instances.
- [`startup-script.sh`](./startup-script.sh) — VM boot script configuring the web server and syncing assets.
