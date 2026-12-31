---
layout: page
title: Welcome aboard the Enterprise
---

Space: the final frontier. Also: YAML, the final-final frontier.

This is the JacobPEvans enterprise: a human-led organization supported by a fleet of robots that handle the boring parts.
It has a billing page rather than a warp core, but the engineering is just as logical, Captain.

**The idea:** humans set direction, AI agents implement, automation runs the boring parts, and humans give the final thumbs-up.
Everything is declared in code, reproducible from a command, and observable end to end.

**The map for all of it:** [docs.jacobpevans.com](https://docs.jacobpevans.com). Start there; the repos are the moving parts, the docs are the assembly diagram.

## Meet the crew

<table>
  <tr>
    <td width="2000">
      <a href="https://github.com/JacobPEvans">
        <img align="left" hspace="8" src="https://jacobpevans.github.io/tiles/platform/cicd.svg" alt="">
        <strong>JacobPEvans HQ</strong></a><br>
      Shared workflows, GitHub-as-code, and a Bedrock-powered assistant<br>
      <em>We built it on Bedrock. Really.</em>
    </td>
    <td width="2000">
      <a href="https://github.com/JacobPEvans-ai">
        <img align="left" hspace="8" src="https://jacobpevans.github.io/tiles/platform/agents.svg" alt="">
        <strong>JacobPEvans AI</strong></a><br>
      AI coding-agent tooling, plugins, evals and benchmarks<br>
      <em>Resistance is futile (and well tested)</em>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/jpe-ansible">
        <img align="left" hspace="8" src="https://jacobpevans.github.io/tiles/platform/ansible.svg" alt="">
        <strong>Ansible Collections</strong></a><br>
      App-organized collections and homelab playbooks<br>
      <em>Playbooks, not play-by-ear</em>
    </td>
    <td>
      <a href="https://github.com/jpe-opentofu">
        <img align="left" hspace="8" src="https://jacobpevans.github.io/tiles/platform/opentofu.svg" alt="">
        <strong>OpenTofu</strong></a><br>
      Provider modules and <code>tf-*</code> stacks, tested with OpenTofu and Terraform<br>
      <em>Plan. Apply. Engage.</em>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/jpe-nix">
        <img align="left" hspace="8" src="https://jacobpevans.github.io/tiles/platform/nix.svg" alt="">
        <strong>Nix</strong></a><br>
      Composable Nix flakes for every machine on the bridge<br>
      <em>It works on my machine. And yours.</em>
    </td>
    <td>
      <a href="https://github.com/jpe-cribl">
        <img align="left" hspace="8" src="https://jacobpevans.github.io/tiles/platform/pipeline.svg" alt="">
        <strong>Cribl</strong></a><br>
      Cribl Stream packs for metrics and telemetry<br>
      <em>Nobody gets Cribl'd on our watch</em>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/jpe-splunk">
        <img align="left" hspace="8" src="https://jacobpevans.github.io/tiles/platform/siem.svg" alt="">
        <strong>Jacob's Splunk Dump</strong></a><br>
      Splunk apps and log analysis<br>
      <em>Neatly organized, despite the name</em>
    </td>
    <td>
      <a href="https://github.com/jpe-siem-observability">
        <img align="left" hspace="8" src="https://jacobpevans.github.io/tiles/platform/observability.svg" alt="">
        <strong>SIEM &amp; Observability</strong></a><br>
      Dashboards, alert rules and wall displays<br>
      <em>All sensors reporting, Captain</em>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/jpe-openbao-plugin-secrets">
        <img align="left" hspace="8" src="https://jacobpevans.github.io/tiles/platform/security.svg" alt="">
        <strong>Jacob's OpenBao Secrets Plugins</strong></a><br>
      OpenBao secrets-engine plugins<br>
      <em>Keeping secrets is our Bao-nus</em>
    </td>
    <td>
      <a href="https://github.com/vct-cribl">
        <img align="left" hspace="8" src="https://jacobpevans.github.io/tiles/platform/context.svg" alt="">
        <strong>VCT Cribl</strong></a><br>
      Cribl Edge and Stream packs for AI-tool telemetry<br>
      <em>Edge-ucation for your logs</em>
    </td>
  </tr>
  <tr>
    <td>
      <a href="https://github.com/vct-splunk">
        <img align="left" hspace="8" src="https://jacobpevans.github.io/tiles/platform/review.svg" alt="">
        <strong>VCT Splunk</strong></a><br>
      Splunk apps for AI observability<br>
      <em>Splunk it like it's hot</em>
    </td>
    <td>
      <a href="https://github.com/dryvist">
        <img align="left" hspace="8" src="https://jacobpevans.github.io/tiles/platform/reef.svg" alt="">
        <strong>dryvist</strong></a><br>
      The original portfolio, now moving out to the orgs above<br>
      <em>Retiring with full honors</em>
    </td>
  </tr>
</table>

## House rules

- **Change things through pull requests.** Repository settings, descriptions, topics and rulesets live in
  [tf-github](https://github.com/JacobPEvans/tf-github); UI changes get overwritten.
- **Conventional Commits** keep the release robots happy: `fix:` is a patch, `feat:` a minor. Major releases are human-only.
- **Pin the moving major tag.** Consumers use `v0` (Ansible `version: v0`, OpenTofu `?ref=v0`), never a commit SHA.
- **Community first.** If a maintained, popular project already does the job, we use it and add a thin layer on top.
- **AI models review every change** before a human signs off, bringing different perspectives to the bridge.
- **Sign your commits** and let CI finish before asking for review.
- **Docs first.** If a question isn't answered at [docs.jacobpevans.com](https://docs.jacobpevans.com), that's a bug.

*Live long and merge.*

---

**Explore further:** [Documentation](https://docs.jacobpevans.com) · [GitHub](https://github.com/JacobPEvans)
