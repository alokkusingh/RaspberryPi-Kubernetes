# Agent Guide

## Scope
- This repository documents Raspberry Pi 4B and MicroK8s cluster setup and operations; the `README.md` is the primary guide.
- Treat this as infrastructure documentation, not an application codebase.

## Working safely
- Preserve the documented ARM64 assumptions and distinguish setup instructions from the current deployed state.
- Do not run cluster, SSH, package installation, or destructive Kubernetes commands while editing docs; ask before performing operational changes.
- Do not add credentials, private keys, or sensitive host details. Clearly flag steps that require values supplied by an operator.
- Keep command examples, prerequisites, and rollback steps consistent when changing procedures.

## Validation
- There is no application build or automated test suite here. For documentation-only changes, review the rendered Markdown and check command names and paths against the surrounding guide.