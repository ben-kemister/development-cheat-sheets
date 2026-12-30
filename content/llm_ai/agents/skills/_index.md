---
title: "Agent Skills"
tags:
- llm
- agent
- skills
---

This page contains information about installing and using agent [skills](https://www.skills.sh/).
<!--more-->

## Topic Specific Pages

{{% children sort="title" description="true" %}}

## What is a skill?

### Skill locations

Global skills are located within the user's home directory, for example:
* `~/.agents/skills/` - Generic location used by many Agents
* `~/.config/opencode/skills/` - OpenCode specific location

Project skills are located within a directory of the git repository, for example:
* `.\.agents\skills\` - Generic location used by many popular agents
* `./.opencode/skills/` - For OpenCode specific skills


## Installing Skills

You generally have 2 options for installing skills:

1. Manual copy - i.e. copy the remote directory to your local skills directory, or
2. Use the `npx skills add` command - see below for details

### CLI installation

1. Install Node.js - see [node.js](../../../tools/nodejs)
2. Install the skill using: `px skills add <SKILL_LOCATION> [--skill <NAME_OF_SKILL>] [--global] [--agent <AGENT_NAME>]`
    For example: `npx skills add https://github.com/bagelhole/devops-security-agent-skills --skill argocd-gitops --global`

> Instructions on the use of the `npx skills` command can be found [here](https://agenticskills.io/learn/npx-skills-cli)


## Handy/Notable Skills

* [kubernetes-specialist](https://www.skills.sh/jeffallan/claude-skills/kubernetes-specialist) - Kubernetes workload deployment, configuration, security, and troubleshooting across single and multi-cluster environments.
* [argocd-gitops](https://www.skills.sh/bagelhole/devops-security-agent-skills/argocd-gitops) - Implement declarative continuous delivery for Kubernetes with ArgoCD.
* [opencode-skill-creator](https://www.skills.sh/antongulin/opencode-skill-creator/opencode-skill-creator) - A skill for creating new skills and iteratively improving them.
  * [opencode-skill-creator - Home page](https://skillcreator.page/)
  * [opencode-skill-creator - GitHub](https://github.com/antongulin/opencode-skill-creator)

