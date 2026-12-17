---
name: pr-media-upload
description: Upload a screenshot, GIF, video or self-contained HTML page and get a permanent public URL to embed in a GitHub PR, issue or comment. Use whenever media has to go into a PR body, since agents cannot use GitHub's drag-drop uploader.
allowed-tools: Bash
---

# PR Media Upload

GitHub's drag-drop attachment uploader needs a browser session, not a token, so an
agent hosts the file on a public S3 bucket and embeds the URL instead.

## Finding `upload.sh`

`upload.sh` lives in this skill's own directory, not in the repo you are working
in. Resolve it from the directory this SKILL.md was loaded from; when the harness
named that directory (for example "Base directory for this skill: `<path>`"),
append `/upload.sh` to that exact path. Set `$upload` once and reuse it; the
examples below assume it.

Locate it only that way, never with `find` or `grep` across the filesystem: a stale
clone of this repo elsewhere (a `/tmp` checkout, a worktree on an old branch) can
match the same path suffix, and an old copy still uploads, just with regressed
behaviour such as a wrong `Content-Type`, so the failure looks like success.

Where each install puts it, for when no base directory was given:

- symlink install: `~/.claude/skills/pr-media-upload/upload.sh`
- Claude plugin: `"$CLAUDE_PLUGIN_ROOT"/skills/pr-media-upload/upload.sh`
- Codex: below `~/.codex/plugins/cache/<marketplace>/pr-media-upload/`
- Antigravity: below `~/.gemini/config/plugins/`, or
  `~/.gemini/config/skills/pr-media-upload/` on the `--agy` symlink install

The script is cwd-independent: run it from any repo, with a relative or absolute
file path.

## Upload and embed

```bash
url=$("$upload" ./screenshot.png)   # stdout is the URL only; progress goes to stderr

gh pr edit 123 --body "$(printf '## Changes\n\n![screenshot](%s)\n' "$url")"
```

- **Images** (`.png .jpg .jpeg .gif .webp .svg`): markdown `![alt](url)`. GitHub
  fetches the image once through its camo proxy and caches it.
- **Video** (`.mp4 .mov .webm`): a raw HTML tag on its own line,
  `<video src="url" controls width="640"></video>`, which GitHub renders as an
  inline player. Video streams directly from S3 to each viewer (no camo), so keep
  clips short. Where a view shows a bare link instead of a player, the link still
  plays the file.
- **Self-contained HTML** (`.html`): served as `text/html`, so the URL opens as a
  page in any browser; the `plan-explainer` skill publishes its pages this way.
  Only for pages with everything inline: sibling files have nowhere to load from.

For several files, upload each, collect the URLs, then write the body once:

```bash
shot=$("$upload" ./before.png)
demo=$("$upload" ./demo.mp4)
gh pr edit 123 --body "$(cat <<EOF
## What changed

![before]($shot)

<video src="$demo" controls width="640"></video>
EOF
)"
```

The same URLs work in issues and comments, anywhere GitHub renders markdown.

## Caveats

- **Public and permanent.** Every object is world-readable with no expiry and no
  auth on read. Upload nothing secret, internal or personal.
- **Write-only credentials.** The uploader can `PutObject` and nothing else, so it
  cannot delete. Deleting an object is a manual admin action (`aws s3 rm` with
  privileged credentials).
- **Random keys** (`pr/YYYY/MM/<uuid>.<ext>`): URLs never collide, and uploading
  the same file again gives a new URL.

## Requirements

`infisical` (logged in, or a machine identity in the environment) and `aws` on
PATH. No AWS profile, `.env` or per-repo setup: the script reads nothing from the
current repo.

## Infrastructure (already provisioned)

| Thing | Value |
|---|---|
| Bucket | `subhanio-pr-assets` (public-read via bucket policy, ACLs disabled) |
| Region | `eu-west-2` |
| URL shape | `https://subhanio-pr-assets.s3.eu-west-2.amazonaws.com/<key>` |
| Uploader IAM user | `pr-assets-uploader` — inline policy `s3:PutObject` on this bucket only |
| Creds | Infisical project `75f1046c-8450-4039-92fd-14472c6a0bd7`, path `/pr-assets` (`dev` + `prod`): `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION` |
