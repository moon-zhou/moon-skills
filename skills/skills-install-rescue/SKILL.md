---
name: skills-install-rescue
description: Install Skills globally with a robust timeout-and-fallback workflow. Use whenever the user asks to install a skill with `npx skills add`, mentions clone timeout errors, wants a fast/reliable global install, or asks for a repeatable skills installation playbook.
---

# Skills Install Rescue

Use this workflow to install a skill globally and recover quickly from repository clone timeout failures.

## Goal
- Install the requested skill globally with a predictable, timeout-aware workflow.
- Fall back automatically to local clone installation when remote add is slow or unstable.

## Required Inputs
- `repo_url`: skill source repository URL (HTTPS, SSH, or local path)
- `skill_name`: target skill to install

## Output
- Global installation completed, or
- Clear failure reason with actionable next step.

## Workflow
1. Build the primary command:
`npx skills add <repo_url> --skill <skill_name> -g -y`

2. Execute with a 30s timeout budget for this first attempt.
If install succeeds, stop.

3. If output contains clone timeout signals (for example `Failed to clone repository`, `Clone timed out`, or command exceeded 30s), run fallback.

4. Fallback: clone source locally, then install from local path.
- `tmp_dir="/tmp/skills-src-$(date +%s)"`
- `rm -rf "$tmp_dir"`
- `git clone --depth 1 <repo_url> "$tmp_dir"`
- `npx skills add "$tmp_dir" --skill <skill_name> -g -y`

5. Verify install:
- Check expected directory exists: `~/.agents/skills/<skill_name>`
- Optionally show folder summary to confirm install contents.

6. Report final status:
- Success: include installed path and command used.
- Failure: include exact failing command, key error line, and next action.

## Error Handling
- If local clone fails: report network/auth issue and suggest checking GitHub connectivity and credentials.
- If local install fails: surface exact CLI error and suggest rerun with same local path for debugging.
- Never stop after first timeout; always try local-clone fallback before concluding failure.

## Command Template
```bash
# First attempt (30s budget)
npx skills add <repo_url> --skill <skill_name> -g -y

# Fallback
tmp_dir="/tmp/skills-src-$(date +%s)"
rm -rf "$tmp_dir"
git clone --depth 1 <repo_url> "$tmp_dir"
npx skills add "$tmp_dir" --skill <skill_name> -g -y

# Verify
test -d ~/.agents/skills/<skill_name> && echo "installed" || echo "missing"
```

## Example
Input:
- `repo_url=https://github.com/anthropics/skills`
- `skill_name=skill-creator`

Expected sequence:
1. Try direct global install with 30s timeout.
2. On timeout, clone to `/tmp/...`.
3. Install from local path globally.
4. Confirm `~/.agents/skills/skill-creator` exists.
