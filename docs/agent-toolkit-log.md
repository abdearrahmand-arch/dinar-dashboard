# AWS Agent Toolkit — Amplify skill install log

Goal: proof that the `aws-amplify` skill was installed in the AWS Agent
Toolkit and used to build this app (hackathon requirement #1).

## 15 December 2026 — installed ✅

Environment:

- AWS CLI `aws-cli/2.44.0` (≥ 2.43.0 required for `aws amplifygen3`)
- Node.js v24.22.1, npm 10.9.4
- Claude Code 2.1.347 as the coding agent

Command run in the project folder:

```bash
aws agent-toolkit add-skill --skill-name aws-amplify --region us-east-1
```

Output:

```
Installed aws-amplify (v3) to Claude Code — ~/.claude/skills.
```

Verification:

```bash
$ aws agent-toolkit list-installed-skills --region us-east-1
{
    "skills": [
        {
            "agent": "Claude Code",
            "name": "aws-amplify",
            "path": "/home/hatch/.claude/skills/aws-amplify/SKILL.md"
        }
    ]
}
```

The skill was then read and followed for this project: Gen 3
(`aws amplifygen3`, `amplify.jsonc`), credentials checked with
`aws amplifygen3 app list`, and — because this MVP is plain HTML with no
`package.json` — the served files live in `public/` and deploy with
`aws amplifygen3 deploy --prebuilt public`, exactly as the skill's
getting-started reference prescribes.

### Troubleshooting note (the "aha")

The first attempts failed with
`Failed to connect to proxy URL: "http://***:***@hatch-egress-proxy:3128"`.
The cause was not the Agent Toolkit endpoint: with no credentials yet, the
CLI's credential chain probed the EC2 instance metadata service
(`http://169.254.169.254/`) through the egress proxy, which refused it.
Setting `AWS_EC2_METADATA_DISABLED=true` fixed every AWS CLI command on
this machine, including the skill install.
