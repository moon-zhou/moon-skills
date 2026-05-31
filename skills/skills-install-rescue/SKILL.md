---
name: skills-install-rescue
description: Use when installing a skill with npx skills add, when skill installation is slow or hangs, when repository clone attempts time out, or when a reliable global skill-install workflow is needed.
---

# Skills Install Rescue

Install once by remote path, then switch quickly to a local clone if the remote path is slow or times out.

## When to Use
- The user asks to install a skill with `npx skills add`.
- The install hangs, exceeds a timeout budget, or fails during repository clone.
- The user wants a repeatable, reliable global install workflow.

## When Not to Use
- The user is editing a skill already installed locally and does not need global installation.
- The failure is unrelated to cloning or network delay, such as a malformed skill package.

## Required Inputs
- `repo_url`: skill source repository URL (HTTPS, SSH, or local path)
- `skill_name`: target skill to install

## Success Criteria
- The skill is installed under `~/.agents/skills/<skill_name>`.
- The installed skill appears in `skills list -g` or `skills ls -g` output.
- Report whether direct install or fallback succeeded.
- If installation fails, report the failing command, key error, and next action.

## Workflow
1. Run the direct install once with a 30 second timeout:
   `npx skills add <repo_url> --skill <skill_name> -g -y`

2. Stop if it succeeds.

3. Switch to fallback on any of these signals:
- `Failed to clone repository`
- `Clone timed out`
- command exceeded 30 seconds
- install hangs with no useful progress

4. Fallback to local clone install:
- `tmp_dir="/tmp/skills-src-$(date +%s)"`
- `rm -rf "$tmp_dir"`
- `git clone --depth 1 <repo_url> "$tmp_dir"`
- `npx skills add "$tmp_dir" --skill <skill_name> -g -y`

5. If the HTTP clone/download path fails, switch to SSH clone and install from that local clone:
- `tmp_dir="/tmp/skills-src-ssh-$(date +%s)"`
- `rm -rf "$tmp_dir"`
- `git clone --depth 1 git@github.com:<owner>/<repo>.git "$tmp_dir"`
- `npx skills add "$tmp_dir" --skill <skill_name> -g -y`

6. Verify the install:
- `test -d ~/.agents/skills/<skill_name>`
- `skills list -g | grep -F "<skill_name> ~/.agents/skills/<skill_name>"`
- Optionally list the installed folder.

7. Report the result with the installed path or the failure details.

## Error Handling
- If the direct install times out, do not retry the same remote install path repeatedly; switch to local clone fallback.
- If `git clone` over HTTPS cannot reach GitHub or times out, retry the clone over SSH and continue the install from that local path.
- If local clone fails, report a likely network or credential problem.
- If local install fails, surface the exact CLI error and suggest rerunning against the same local path for debugging.
- Do not claim success before verifying the installed directory exists.
- Do not claim success from directory existence alone if `skills list -g` still does not show the skill.

## Common Mistakes
- Stopping after the first timeout instead of switching strategies.
- Reporting success from command output alone without checking `~/.agents/skills/<skill_name>`.
- Stopping after an HTTPS clone failure instead of retrying with SSH.
- Verifying only with `test -d` and skipping `skills list -g` or `skills ls -g`.
- Repeating the same slow remote install instead of using the local clone path.
- Treating package-structure errors as clone-timeout problems.

## Command Template
```bash
# First attempt (30s budget)
npx skills add <repo_url> --skill <skill_name> -g -y

# Fallback
tmp_dir="/tmp/skills-src-$(date +%s)"
rm -rf "$tmp_dir"
git clone --depth 1 <repo_url> "$tmp_dir"
npx skills add "$tmp_dir" --skill <skill_name> -g -y

# HTTPS clone failed -> SSH fallback
tmp_dir="/tmp/skills-src-ssh-$(date +%s)"
rm -rf "$tmp_dir"
git clone --depth 1 git@github.com:<owner>/<repo>.git "$tmp_dir"
npx skills add "$tmp_dir" --skill <skill_name> -g -y

# Verify
test -d ~/.agents/skills/<skill_name> && echo "installed" || echo "missing"
skills list -g | grep -F "<skill_name> ~/.agents/skills/<skill_name>"
```

## Example
Input:
- `repo_url=https://github.com/anthropics/skills`
- `skill_name=skill-creator`

Expected behavior:
1. Try the direct global install once.
2. On timeout, clone to `/tmp/...`.
3. If HTTPS clone fails, retry the clone over SSH.
4. Install from the local clone.
5. Verify `~/.agents/skills/skill-creator` exists.
6. Confirm `skills list -g` shows `skill-creator ~/.agents/skills/skill-creator`.
