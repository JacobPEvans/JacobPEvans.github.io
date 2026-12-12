---
layout: page
title: Welcome aboard the Enterprise 🖖
---

Space: the final frontier. Also: YAML, the final-final frontier.

This is the JacobPEvans enterprise: a human-led organization supported by a fleet of robots that handle the boring parts.
It has a billing page rather than a warp core, but the engineering is just as logical, Captain.

**The idea:** humans set direction, AI agents implement, automation runs the boring parts, and humans give the final thumbs-up.
Everything is declared in code, reproducible from a command, and observable end to end.

**The map for all of it:** [docs.jacobpevans.com](https://docs.jacobpevans.com). Start there; the repos are the moving parts, the docs are the assembly diagram.

## Meet the crew

| Org | What it holds | Tagline |
| --- | --- | --- |
| [JacobPEvans HQ](https://github.com/JacobPEvans) | Shared workflows, GitHub-as-code, and a Bedrock-powered assistant | We built it on Bedrock. Really. |
| [JacobPEvans AI](https://github.com/JacobPEvans-ai) | AI coding-agent tooling, plugins, evals and benchmarks | Resistance is futile (and well tested) |
| [Ansible Collections](https://github.com/jpe-ansible) | App-organized collections and homelab playbooks | Playbooks, not play-by-ear |
| [OpenTofu](https://github.com/jpe-opentofu) | Provider modules and `tf-*` stacks, tested with OpenTofu and Terraform | Plan. Apply. Engage. |
| [Nix](https://github.com/jpe-nix) | Composable Nix flakes for every machine on the bridge | It works on my machine. And yours. |
| [Cribl](https://github.com/jpe-cribl) | Cribl Stream packs for metrics and telemetry | Nobody gets Cribl'd on our watch |
| [Jacob's Splunk Dump](https://github.com/jpe-splunk) | Splunk apps and log analysis | Neatly organized, despite the name |
| [SIEM & Observability](https://github.com/jpe-siem-observability) | Dashboards, alert rules and wall displays | All sensors reporting, Captain |
| [Jacob's OpenBao Secrets Plugins](https://github.com/jpe-openbao-plugin-secrets) | OpenBao secrets-engine plugins | Keeping secrets is our Bao-nus |
| [VCT Cribl](https://github.com/vct-cribl) | Cribl Edge and Stream packs for AI-tool telemetry | Edge-ucation for your logs |
| [VCT Splunk](https://github.com/vct-splunk) | Splunk apps for AI observability | Splunk it like it's hot |
| [dryvist](https://github.com/dryvist) | The original portfolio, now moving out to the orgs above | Retiring with full honors |

## House rules

- **Change things through pull requests.** Repository settings, descriptions, topics and rulesets live in
  [tofu-github](https://github.com/JacobPEvans/tofu-github); UI changes get overwritten.
- **Conventional Commits** keep the release robots happy: `fix:` is a patch, `feat:` a minor. Major releases are human-only.
- **Pin the moving major tag.** Consumers use `v0` (Ansible `version: v0`, OpenTofu `?ref=v0`), never a commit SHA.
- **Community first.** If a maintained, popular project already does the job, we use it and add a thin layer on top.
- **AI models review every change** before a human signs off, bringing different perspectives to the bridge.
- **Sign your commits** and let CI finish before asking for review.
- **Docs first.** If a question isn't answered at [docs.jacobpevans.com](https://docs.jacobpevans.com), that's a bug.

*Live long and merge.* 🖖

---

**Explore further:** [Documentation](https://docs.jacobpevans.com) · [GitHub](https://github.com/JacobPEvans)
