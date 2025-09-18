# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a base container image for Python Prometheus exporters designed for lightweight deployment in Kubernetes clusters. The repository creates a Docker image with Python 3.9, OpenShift REST client libraries, and common Python packages used by Prometheus exporters.

## Build Commands

- **Build container image**: `make docker-build` or `make build`
- **Build and push to registry**: `make docker-push` or `make push`
- **Clean up images**: `make clean`
- **Build everything**: `make` or `make all`

## Container Engine Configuration

The build system automatically detects Docker or Podman via the `CONTAINER_ENGINE` variable. Container engine configuration is stored in `.docker/` directory.

## Image Configuration

Image naming and versioning is controlled by variables in `project.mk`:
- `IMAGE_REGISTRY`: defaults to `quay.io`
- `IMAGE_REPOSITORY`: defaults to current user
- `IMAGE_NAME`: `managed-prometheus-exporter-base`
- Version format: `MAJOR.MINOR.COMMIT_COUNT-SHORT_COMMIT`

## App-SRE Integration

The repository includes scripts for App-SRE CI/CD:
- `hack/app_sre_pr_check.sh`: Builds image for PR validation
- `hack/app_sre_build_deploy.sh`: Builds and pushes to registry (requires `QUAY_USER` and `QUAY_TOKEN`)

## Container Image Contents

The base image (UBI8 minimal) includes:
- Python 3.9
- OpenShift REST client library (version configurable via `ocpythonlibver` ARG)
- Essential Python packages: `prometheus_client`, `paramiko`, `pyyaml`, `boto3`, `slackclient`
- Working directory: `/openshift-python`