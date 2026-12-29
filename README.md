# Verdo Team Decisions

Verdo helps a team make a decision and keep a record of it. This plugin connects Claude to
Verdo's hosted MCP server, so Claude can propose a decision for your workspace, check how
the vote is going, and look up how the team decided similar questions before.

**The agent proposes, a person decides.** No tool invites people, sends notifications, or
closes or settles a decision. A proposed decision opens in the workspace's Verdo dashboard
with nobody invited. Its owner shares the voter link with the team and makes the call there.

## What Claude can do

| Tool | What it does |
|---|---|
| `create_decision` | Proposes a decision with a title, options, a voting method and a deadline. Nobody is invited or notified, and the deadline starts counting when the decision is created. |
| `check_decision` | Reads a decision's status, the vote count per option, its owner and the chosen option. |
| `list_decisions` | Lists or searches the decisions in the workspace. |
| `get_close_summary` | Read only. Says who makes the call, gives the dashboard link and the tally, so Claude can ask that person to decide. |
| `search_decisions` | Read only. Finds past decided decisions whose title matches, newest first. |
| `get_precedent` | Read only. Returns one past decision's record: the chosen option, the owner, the votes per option, and the rationale when it was approved for sharing. |

A past decision is a record, not consent. Claude never treats an earlier outcome as
permission to act on a new question.

## Voting methods

- **Single choice**: each voter picks one option. This is the default.
- **Ranked choice**: voters rank the options by preference.
- **Approval**: voters approve any number of options.
- **Dot voting**: voters spread a fixed number of dots across the options.

## Who decides

- **Majority**: the option with the most votes wins. This is the default.
- **Consensus**: everyone must agree.

Owner and approver modes need a named person, so you set them up when you create the
decision in the Verdo dashboard.

## Signing in

The first time Claude uses a Verdo tool, you connect your Verdo workspace and approve the
access. Claude then works only within that workspace.
