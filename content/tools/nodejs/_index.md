---
title: "Node.js"
tags:
- node
- javascript
---

[Node.js](https://nodejs.org/en) is a free, open-source, cross-platform JavaScript runtime environment that executes 
JavaScript code outside of a web browser.
<!--more-->

## Topic Specific Pages

{{% children sort="title" description="true" %}}

## Installation

You have 2 main options for installing Node.js, you can:

1. Use the installation binary from the [Node.js download page](https://nodejs.org/en/download), or
2. Use [NVM (Node Version Manager)](https://www.nvmnode.com/) which allows you to easily install, manage, and work with multiple Node.js versions.

### NVM (Node Version Manager)

To install NVM (Node Version Manager) see the [Download NVM page](https://www.nvmnode.com/guide/download.html)

> WARNING: As of 13 Dec 2026 v2.0.0 of NVM did not seem to work as expected.

#### Handy NVM Commands

| Command | Example | Description |
| --- | --- | --- |
| `nvm list available --lts` | `nvm list available --lts` | Lists the LTS versions of Node.js available for installation |  
| `nvm install <VERSION>` | `nvm install 26.15.0` | Downloads the specified version of Nod.js |
| `nvm ls` | `nvm list` | Lists the installed versions of Node.js managed by NVM |
| `nvm use <VERSION>` | `nvm use 26.15.0` | Activates an installed Node.js version |

## Node CLI commands

| Command | Description | 
| ---- | ----- |
| `node -v` | Displays the version of Node |
| `npm -v` | Displays the version of NPM |


