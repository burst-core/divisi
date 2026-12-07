# divisi

C and C++ library in the burst family of cloud-bursting libraries. It runs a
function over many items on AWS ECS Fargate workers in the user's own AWS
account. All AWS work goes through burst-core
(https://github.com/burst-core/burst-core): `burst-core setup` provisions the
resources, `burst-core job` runs jobs from the caller (burst-core#97), and
`burst-core worker exec` is the worker image's entrypoint (burst-core#98).
divisi itself has no AWS code.

Owner: Scott Friedman. Apache-2.0. Versions stay 0.x until Scott says
otherwise: no 1.x in tags, CHANGELOG headings, CITATION.cff, docs or defaults.

## Where status lives

On GitHub only: https://github.com/burst-core/divisi

- Issues: one per unit of work, labelled by type, priority and scope.
- Milestones: phases and releases.
- Board: Scott's user project "burst family", shared with burst-core and the
  other language libraries.

Record decisions and progress as issue comments. Do not add plan, status,
progress or TODO files to the repo.

## The contract

burst-core's ARCHITECTURE.md is the cross-language wire contract: S3 key
schema, manifest and status JSON, the task/result JSON envelope, error types,
cost display format, config file, session IDs. This library's identifiers:
session-ID prefix `c_`, manifest `language` `"c"`, ECR repository
`burst-workers-c`, image tags `{env-hash}-{arch}` (amd64 default, arm64
optional). Do not change wire formats from this repo; open an issue in
burst-core.

## Toolchain

C11 core with a C ABI (JSON text in and out, opaque handles, setters instead of
struct layouts) and a header-only C++17 wrapper. CMake 3.21 or later. gcc/g++
to start; worker images are built from source in Docker for linux/amd64 or
linux/arm64. No exception may cross the C ABI.

## Commands

No build yet. CMake targets will be `divisi::divisi` (C) and `divisi::cxx`
(header-only C++).

## Conventions

- Conventional commits: `feat:`, `fix:`, `chore:`, `ci:`, `docs:`, `test:`
  (optional scope).
- CHANGELOG.md follows Keep a Changelog: add entries under `[Unreleased]` with
  the change; move them to a version section at release time.
- No real AWS in unit tests. Integration tests run against the substrate AWS
  emulator (github.com/scttfrdmn/substrate) via `AWS_ENDPOINT_URL`.
