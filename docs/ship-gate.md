# Amplify Your Ideas — ship gate checklist

Deadline: **15 January 2027, 23:59 PT**. Category: **Commercial Potential**
(`#commercial-potential`). Morocco is not on the excluded-countries list
(verified against the official rules on 15 Dec 2026).

| # | Requirement | Status |
|---|-------------|--------|
| 1 | Proof the `aws-amplify` skill was installed via AWS Agent Toolkit and used | ✅ Installed 15 Dec 2026 (`Installed aws-amplify (v3) to Claude Code`), verified with `list-installed-skills`, and followed for the deploy setup — see `agent-toolkit-log.md`. |
| 2 | Live app on Amplify free tier, public URL during judging | ✅ Live 15 Dec 2026: https://dinar-dashboard.amplify.app (production, eu-north-1 Stockholm — the free/Basic plan region; deployment from GitHub `main`, output `public/`, verified loading). Pushes to `main` auto-deploy. |
| 3 | Public GitHub repo with code + README + OSI licence | ✅ Live 15 Dec 2026: https://github.com/abdearrahmand-arch/dinar-dashboard (public, MIT detected by GitHub, README renders). Uploaded via GitHub web UI in 3 commits, so remote history differs from the local one — reconcile before the next push. |
| 4 | Demo video under 3 minutes | ⏳ Script from the live app once deployed. |
| 5 | Builder Center article, 500+ words, category tag, running cost | ⏳ Draft after deploy so it can quote the real URL and $0 cost. Note: his earlier "Dinar Dashboard" article exists; the submission article must describe this new build. |

## Timeline

- Week 1 (15–21 Dec): MVP ✅, skill proof, repo, first Amplify deploy.
- Weeks 2–3: Amplify backend (auth + Postgres) so each seller has an
  account; phone testing.
- Week 4 (5–11 Jan): article + demo video.
- 12–14 Jan: full ship-gate verification, submit at least a day early.

Nothing is posted or submitted without Abderrahmane's go-ahead.
