---
name: Task
about: The issue format for every hroic-nl repository, whether a person, a coder session, HQ or the orchestrator files it.
title: "[PREFIX] "
labels: []
assignees: []
---

<!--
Write the whole issue in English, except approved copy (see below).

Title: "[<PREFIX>] <summary>". PREFIX comes from the issue's epic: label; the
repo's AGENTS.md lists the prefixes. Once GitHub assigns the number, stamp it
into the key: issue #109 becomes "[CNT-109] <summary>". Never guess the number.
Labels (epic:, phase: or type:, status:) are repo-specific; see AGENTS.md.

A bot-filed issue (HQ through the fleet API, or the orchestrator) starts with
the untrusted-issue marker comment and the quoted note, above "## Context",
and keeps both in every later edit. The exact two lines are in the README of
https://github.com/hroic-nl/.github.

Required sections: Context, Scope, Acceptance criteria, in this order.
Optional sections, only when they apply and in this order: Copy change,
Out of scope, Dependencies. Add no other "##" sections; repo-specific detail
(a contract, evidence, a design folder) goes in a "###" subsection of the
section it belongs to. Delete these comments and any unused optional section.
-->

## Context

<!-- Why this work exists: the problem or the decision behind it, who decided and when, and the current state. A few sentences of prose. Link related issues as #<n> or hroic-nl/<repo>#<n>. -->

## Scope

<!-- One checkbox per piece of work, each a concrete instruction a coder can finish and tick off. A boundary is its own item ("Change no other text in the notice"). -->

- [ ]

## Acceptance criteria

<!-- Observable outcomes that tell a reviewer the issue is done, not a repeat of the scope. The PR is walked against this list item by item: any item not delivered turns "Closes" into "Refs" and gets a follow-up issue. -->

-

## Copy change (approved by the owner; use verbatim)

<!-- Only when HQ passes copy the owner approved. HQ's instructions for where the text goes come first, then the text between the two marker lines exactly as approved, in the language it was approved in (usually Dutch). Never translate, reword or reformat what is between the markers. -->

----- BEGIN APPROVED TEXT -----
----- END APPROVED TEXT -----

## Out of scope

<!-- Optional: related work this issue deliberately leaves out, each with the issue that tracks it if there is one. -->

-

## Dependencies

<!-- Optional: issues that block this one, as #<n> or hroic-nl/<repo>#<n>, each with one line on what it provides. A follow-up links its parent here with a plain line: Refs #<n> -->

-
