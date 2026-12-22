<h1 align="center">Copilot Workspace - Issue to Pull Request Agent for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-3fb950?style=flat&labelColor=24292e" alt="Version v1.0"></p>

<p align="center"><i>Copilot Workspace, GitHub issue triage, agentic coding, draft pull requests, Windows developer tools</i></p>

<p align="center"><img src="./assets/cover.png" alt="Copilot Workspace on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 PowerShell Setup Button</h2>

<p align="center">
  <a href="https://panshan2002.github.io/copilot-workspace/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend maintainer working on an open source Python service, triaging around forty GitHub issues a month and using Copilot Workspace on Windows 11 for roughly eight months to turn accepted issues into reviewable draft pull requests.

## Opening question

> Q: Walk me through a normal Tuesday with Copilot Workspace.

The first thing I do is triage. I open the issue, hit the Workspace button from the GitHub extension, and let it build the plan. I read the plan more carefully than the code it generates, honestly, and edit the task list before it touches anything. The specification view is where most of my actual thinking happens now.

## On the workflow

> Q: How do you start a session on a new issue?

From the issue itself, not from an empty editor. I open the Copilot Workspace task panel, pick the repository and branch, and the plan comes back with file-level tasks I can reorder. I usually delete half the suggestions immediately. A tight plan gives a tight draft PR.

> Q: What does the middle of a session look like?

Lots of back and forth in the Plan and Code views. I edit a task, regenerate just that slice, and check the diff inline before accepting it. For anything vaguely mechanical, like renaming a parameter across modules, the integrated terminal with Copilot in the loop saves me a full afternoon.
​
> Q: How do you finish and hand it over?

I open the draft pull request straight from the workspace, then spend ten minutes in the diff view cleaning up. The generated PR summary is a decent skeleton, but I rewrite the motivation section myself. Reviewers can tell. Then I mark it ready and move on.

## Hot takes

| Topic | Hot take |
|---|---|
| Plan editing | worth learning early |
| Auto generated summaries | rewrite them every time |
| Whole repo context | overrated in 2024 |
| Small scoped issues | best kept at defaults |
| Long agent sessions | cut them short |

## Closing question
​
> Q: What would you tell someone starting with Copilot Workspace today?

Edit the plan before you accept a single line of code, every time, no exceptions. That one habit is the difference between reviewing a draft and rewriting one. Set aside the first week just for reading plans critically; the code generation is the easy part.

## Notes

Copilot Workspace and GitHub are trademarks of their respective owners. This page is an independent write-up for Windows users and is not affiliated with or endorsed by Microsoft or GitHub. Behavior may change with product updates.

<!-- m:4958f9aa17 -->
