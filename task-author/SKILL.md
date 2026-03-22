---
name: task-author
description: Create competitive coding tasks for the Kagento platform. Use when authoring challenges with Docker-based user environments, automated test scoring, and reference solutions. Triggers on "create task", "new challenge", "kagento task", or task authoring workflows.
---

# Task Author Skill

You are helping create tasks for the Kagento competitive coding platform (kagento.io). Follow this protocol exactly.

## Task Directory

Tasks are authored as raw source directories:

```
tasks/{slug}/
  task.yaml          # Task metadata + public description (required)
  solution/
    solve.sh         # Script that reproduces the solved state (required)
  user/              # User image build context
    Dockerfile       # Container image contestants work in (required)
    TASK.md          # Private task description COPYed into image
    (skeleton files) # Any files COPYed into the image
  test/              # Test image build context
    Dockerfile       # Test/scoring image (required)
    run_tests.py     # Checker script COPYed into image
    (test data)      # Any other files COPYed into the image
```

### CLI Commands

| Command                    | Description                                    |
|----------------------------|------------------------------------------------|
| `kagento task init <slug>` | Scaffold a new task directory                  |
| `kagento task state [path]`| Show current state                             |
| `kagento task validate [path]` | Lint task.yaml + check required files      |
| `kagento task build [path]`| Build Docker images locally (for local testing)|
| `kagento task test [path]` | Run test image against solution, show score    |
| `kagento task test --watch`| Auto-rebuild + retest on file changes          |
| `kagento task run [path]`  | Start interactive shell, play task locally     |
| `kagento task submit [path]`| Upload source + trigger server-side build     |
| `kagento task publish --build-id=X` | Promote a completed build to published |
| `kagento task publish --draft` | Same but keeps status as draft              |
| `kagento task list`        | Show published tasks (--all for drafts too)    |
| `kagento task unpublish <slug>` | Set task status back to draft             |
| `kagento task delete <slug>`    | Archive task (soft delete)                |

### Build Pipeline

| Command              | Input        | Output      |
|----------------------|--------------|-------------|
| `kagento task build` | raw          | local Docker images (for testing) |
| `kagento task test`  | raw          | (runs tests locally) |
| `kagento task submit`| raw          | server-side build (Kaniko + SBOM + scan + sign) |
| `kagento task publish`| build ID    | published task on platform |

**Local dev flow**: `build` → `test` → `run` (iterate locally)
**Submission flow**: `submit` → `publish` (server-side build with full pipeline)

### Image Size Limit

Each Docker image (user and test) must be under **1 GB**. The CLI enforces this during `kagento task build`.

## Three Descriptions: Public vs Detail vs Private

- **Public one-liner** (`short_desc` in `task.yaml`): Shown on task cards in the task list. Does not reveal implementation details.
- **Public detail** (`description` in `task.yaml`): Optional markdown shown on the task detail page. Use for rules, examples, and tips that are OK to reveal before starting. Leave empty/omit for tasks that should keep everything secret until SSH.
- **Private description** (`user/TASK.md`): The full task instructions that the player sees after SSH-ing into the container. This file lives in the `user/` build context and is COPYed into the image as `/workspace/TASK.md`. Always contains the complete spec.

## task.yaml v1 Spec

```yaml
version: 1
slug: {slug}               # URL-safe identifier, matches directory name
title: "Human Title"        # Display title (max 256 chars)
short_desc: "One-liner"     # Brief public description for cards/lists
description: |              # Optional public markdown for task detail page
  ## Overview               # Omit entirely for "mystery" tasks
  ...
difficulty: easy|medium|hard|extreme
container_size: nano|micro|small|medium|large   # See sizes below
time_limit_sec: 600         # Session wall-clock limit in seconds
```

### Container Sizes

| Size   | CPU   | Memory | Use case                        |
|--------|-------|--------|---------------------------------|
| nano   | 0.25  | 512MB  | Simple scripting tasks          |
| micro  | 0.5   | 1GB    | Lightweight tasks               |
| small  | 1.0   | 2GB    | Standard coding challenges      |
| medium | 2.0   | 4GB    | Build/compile tasks             |
| large  | 4.0   | 8GB    | ML, heavy computation           |

## user/Dockerfile

The contestant's working environment. The build context is the `user/` directory, so all files COPYed must be in that folder. Requirements:

- Base on a minimal image (ubuntu:22.04, python:3.11-slim, etc.)
- Install only necessary tools + a basic editor (vim/nano)
- Create a `contestant` user (non-root)
- Set up `/workspace` as the working directory owned by `contestant`
- COPY `TASK.md` (in user/ dir) to `/workspace/TASK.md`
- COPY skeleton files to the expected solution path
- End with `CMD ["sleep", "infinity"]`

```dockerfile
FROM ubuntu:22.04

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        python3 vim nano \
    && rm -rf /var/lib/apt/lists/*

RUN useradd -m -s /bin/bash contestant
RUN mkdir -p /workspace && chown contestant:contestant /workspace

COPY TASK.md /workspace/TASK.md
RUN chown contestant:contestant /workspace/TASK.md

COPY main.py /workspace/main.py
RUN chown contestant:contestant /workspace/main.py

USER contestant
WORKDIR /workspace
CMD ["sleep", "infinity"]
```

## test/Dockerfile

The scoring image. The build context is the `test/` directory, so all files COPYed must be in that folder. Requirements:

- Base on a minimal image with the language runtime
- COPY the test script from the test/ directory
- Mount point: `/workspace` (read-only volume mount at runtime)
- ENTRYPOINT runs the test script

## Scoring Contract

The test image **must** print exactly one line of JSON to stdout:

```json
{"score": 0-100, "tests_passed": N, "tests_total": N}
```

### Fields

| Field          | Type | Required | Description                              |
|----------------|------|----------|------------------------------------------|
| `score`        | int  | yes      | 0-100, percentage score                  |
| `tests_passed` | int  | yes      | Number of individual tests passed        |
| `tests_total`  | int  | yes      | Total number of individual tests         |
| `details`      | obj  | no       | Arbitrary extra data (stored in DB)      |
| `error`        | str  | no       | Error message if something went wrong    |

### Exit codes

- **Exit 0** = scoring completed (even if score is 0). The JSON is parsed.
- **Non-zero exit** = checker infrastructure error. The backend treats this as a system failure, not a contestant failure.

### Rules

1. Always exit 0 if the test script ran to completion, even if the solution is wrong (score: 0).
2. Only exit non-zero for infrastructure problems (missing files, broken test harness).
3. The `score` field must be an integer between 0 and 100 inclusive.
4. `tests_passed` and `tests_total` must be non-negative integers where `tests_passed <= tests_total`.
5. The JSON must be the **only content on stdout**. No debug output, no extra lines.
6. Stderr is ignored by the backend — use it for debug logging if needed.

### Test script pattern

```python
import json, subprocess, sys

def main():
    total = ...  # number of test cases
    passed = 0

    try:
        result = subprocess.run(
            ["python3", "/workspace/main.py"],
            capture_output=True, text=True, timeout=30,
        )
        # ... compare result.stdout against expected ...
        passed = count_passing_tests(result.stdout, expected)
    except subprocess.TimeoutExpired:
        print(json.dumps({"score": 0, "tests_passed": 0, "tests_total": total, "error": "Timed out"}))
        sys.exit(0)
    except Exception as e:
        print(json.dumps({"score": 0, "tests_passed": 0, "tests_total": total, "error": str(e)}))
        sys.exit(0)

    score = int((passed / total) * 100)
    print(json.dumps({"score": score, "tests_passed": passed, "tests_total": total}))

if __name__ == "__main__":
    main()
```

## Reference Solution (solve.sh)

The `solution/solve.sh` script must reproduce the solved state when executed inside the user container.

### Pattern

```bash
#!/bin/bash
cat > /workspace/main.py << 'EOF'
#!/usr/bin/env python3
# ... complete solution code ...
EOF
```

The script can do anything needed: create files, install packages, modify configs, run commands. It is executed inside a running user container during `kagento task test`.

### `kagento task test` Flow

1. Detect state: if built, `docker load` from tars; if raw, build from Dockerfiles
2. Start the user image as a running container
3. Copy `solution/solve.sh` into the container and execute it
4. Run the test image with the container's `/workspace` as a volume
5. Parse and display the scoring JSON

## Checklist

Before considering a task complete:

- [ ] `task.yaml` has all required fields and version is 1
- [ ] `user/Dockerfile` builds, creates contestant user, has skeleton file
- [ ] `user/TASK.md` contains full task description (COPYed into image as `/workspace/TASK.md`)
- [ ] `short_desc` in `task.yaml` is a concise public description (no spoilers)
- [ ] `description` in `task.yaml` is set (or intentionally omitted for mystery tasks)
- [ ] `test/Dockerfile` builds, outputs valid scoring JSON
- [ ] `solution/solve.sh` exists, is executable, and reproduces the solved state
- [ ] Reference solution scores 100 via `kagento task test`
- [ ] `slug` in task.yaml matches the directory name
- [ ] `time_limit_sec` in task.yaml matches what TASK.md states
