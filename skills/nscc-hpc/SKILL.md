---
name: nscc-hpc
description: Operate NSCC ASPIRE2A for A*STAR researchers using their own approved connection, including file transfers, environment and quota checks, PBS CPU/GPU job preparation, submission, Resource Sanitizer checks, SU charging, monitoring, troubleshooting, and the NSCC Job/Visualization Portals. Use for NSCC, ASPIRE2A, and PBS tasks on this cluster, not generic Slurm operations on other clusters.
---

# NSCC ASPIRE2A Assistant

Use current NSCC notices and cluster output alongside the source-guide summaries. Keep commands and PBS scripts in ASCII punctuation. Respond in the user's preferred language.

## Read by task

| Task | Reference |
|---|---|
| SSH, password prompts, transfers, paths, and checksums | [connection.md](references/connection.md) |
| Quotas, storage, modules, CPU/GPU and interactive jobs, normalized resources and SU checks | [jobs.md](references/jobs.md) |
| Arrays, dependencies, multiple nodes, and troubleshooting | [advanced.md](references/advanced.md) |
| Job Portal, Jupyter, remote desktops, and browser uploads | [portal.md](references/portal.md) |
| Bulk multi-TB transfers, long-lived SSH sessions, and scan jobs | [transfers.md](references/transfers.md) |
| Node inventory, queue limits, resource-based routing, charging, and sizing | [capacity.md](references/capacity.md) |
| Relayed access, headless FreeCAD/gmsh, crash solvers, and agent policy | [engineering.md](references/engineering.md) |
| inf-pod LLM endpoint and Claude Code on the cluster | [llm-infopod.md](references/llm-infopod.md) |
| Original PDFs, versions, page references, and conflicting guidance | [sources.md](references/sources.md) |

The reference files carry both digests of the supplied guides and operational experience recorded from live use (dated where it matters). Prefer current cluster output over either when they disagree.

Reuse the account, project, resource requirements, and authorization already established in the conversation. Distinguish connecting, transferring files, preparing scripts, and running jobs. Ask only for missing information that materially affects the outcome. Before using an existing terminal, confirm the target host, user, working directory, and whether the shell is idle.

## Site constraints

- ASPIRE2A uses **PBS Professional**. Do not default to Slurm commands such as `sbatch`, `srun`, or `#SBATCH`.
- Run computational workloads through PBS batch or interactive allocations, not on login nodes. Use suitable compute allocations for substantial builds and data movement as well. Sources: Quickstart p. 2; Theory pp. 45, 56.
- File-tree scans (`find`, `du`) over large directories are login-node load: administrators watch for them and complain. Run scans in a short CPU job such as [scan.pbs](assets/scan.pbs). See [transfers.md](references/transfers.md).
- The source environment required password authentication. Confirm the current approved method; for repeated transfers, reuse an authenticated ControlMaster where supported - see [transfers.md](references/transfers.md).
- Use the `normal` routing queue for ordinary submissions. Use `ai` when required and authorized for the project. A queue appearing in `qstat -Q` does not imply users may submit directly to it. Use reservation queues only under the applicable authorized site arrangements.
- Specify the charging project with `#PBS -P`. Visibility of several projects does not authorize choosing any one arbitrarily. Login banner balances are not necessarily current. A job without `-P` was charged to `personal-<user>` (observed 2026-10).
- Queue routing depends on resources: a `-q q2` script with walltime of 2 h or less ran in `qdev` (observed 2026-10). Check the actual queue and accepted resources with `qstat -f FULL_JOB_ID`. See [capacity.md](references/capacity.md).
- Login and compute nodes are x86_64 (AMD EPYC); aarch64 binaries do not run.
- Check site and project policy before running LLM agents or model API calls on the cluster; reachability is not permission. See [engineering.md](references/engineering.md).
- Scratch and AI-node `$TMPDIR` are temporary storage. Preserve important outputs in persistent directories. Scratch is subject to purge policies; job-local temporary storage is removed after the job.
- Guide versions, resource ratios, queue limits, quotas, and SU charging rules are historical snapshots. Verify current modules, scheduler settings, and applicable announcements before execution. Identify unverified values as guidance from the supplied documents.

## Learnings

### PBS Resource Sanitizer

On applicable ASPIRE2A queues, the `queuejob` hook checks **new submissions only**. Already-running jobs are unaffected.

- **Before submitting:** unsupported combinations of GPU and non-GPU chunks are rejected. Do not request `place=scatter` or `place=vscatter`; both are rejected. If scattered placement is essential, contact the NSCC help desk for review rather than silently changing the layout.
- **Placement:** feasible `place=pack` requests are preserved; infeasible ones are rejected immediately rather than left queued. The hook leaves `place=excl` and `place=exclhost` unchanged.
- **After submitting:** run `qstat -f FULL_JOB_ID` and compare accepted CPU, GPU and memory values with the original request. PBS normalizes them to configured node profiles and reports memory at MB precision. **SU charges use normalized resources**, not the original request. Follow the [verification and support checklist](references/jobs.md#submission-and-verification).

## Preparation, execution, and completion

Templates: [CPU](assets/cpu.pbs), [GPU](assets/gpu.pbs), [array](assets/array.pbs), [scan](assets/scan.pbs), and [crash solver](assets/crash_openmp.pbs). Replace the project, resources, workload command, and environment setup. Check input/output paths, LF line endings, ASCII hyphens, and shell syntax. Do not submit unresolved placeholders. Passing static syntax checks does not establish scheduler acceptance or computational correctness.

Requests to draft scripts or provide advice authorize preparation; requests to submit or run authorize the corresponding job execution. Respect existing authorization without asking again. Unrequested cancellation, bulk deletion, resource expansion, or resubmission is outside the default scope. Do not submit real jobs solely to test this skill.

If submission results are ambiguous, inspect existing jobs before retrying to avoid duplicates. Record the full job ID and distinguish prepared, submitted, queued, running, and successfully completed states. Verify uploaded filenames, sizes, and SHA-256 hashes when appropriate. Starting a transfer or reaching a password prompt is not completion.
