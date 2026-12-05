# Hybrid Cloud Auto-Scaler & Cost Optimization

A hybrid cloud auto-scaling controller bridging a local **Ubuntu VirtualBox** environment with **Google Cloud Platform (GCP) Compute Engine** to handle traffic spikes without over-provisioning on-premise hardware.

## Architecture & Workflow
- **Local Workload Service ([`app.py`](./app.py)):** Lightweight Flask application running on the primary local VM.
- **Resource Monitor & Scaler ([`monitor.py`](./monitor.py)):** Polls local CPU utilization and triggers GCP Compute Engine API provisioning when utilization crosses the scale-out threshold, then tears down secondary cloud instances during scale-in to optimize cost.
- **Bootstrap ([`startup.sh`](./startup.sh)):** Configures and launches the workload service on newly provisioned cloud instances.
