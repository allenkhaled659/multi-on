<h1 align="center">Multi On - AI Browser Automation for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-166534?style=flat" alt="Release 2026"></p>

<p align="center"><i>Multi On - browser automation, AI agents, form filling, data extraction, Windows</i></p>

<p align="center"><img src="./assets/cover.png" alt="Multi On on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🚀 Download Button</h2>

<p align="center">
  <a href="https://allenkhaled659.github.io/multi-on/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A is an operations analyst at a logistics firm who has run Multi On for about eight months. Most days the agent handles supplier portal lookups, freight quote forms and weekly status exports that used to eat his mornings.

## Opening question

> Q: What does Multi On actually do for you on a normal day?

It replaces the tab hopping I used to do. I set up an agent task against our supplier portal, tell it what to fill and what to pull back, and it runs the forms and extracts the order status table into a file. I check the results and move on. The agent task editor is where I spend most of my time.

## On the workflow

> Q: How do you start a new job in Multi On?

I open a fresh agent session and record the first run by hand. The recorder watches my clicks and form entries and turns them into a task step list, which I can then edit. Starting from a recording instead of writing steps blind saves me from guessing selectors. I name the session after the site and the week.

> Q: What does the middle of a session look like?

Mostly babysitting edge cases. The step list shows where the agent stalled, and I open the run log to see what the page returned. If a dropdown added a new value, I patch that step's mapping and resume from there instead of running the whole task again. The resume button gets a workout.

> Q: How do you wrap up and hand results off?
​
Each task ends with an export step. I have the agent write the extracted table to CSV, then I spot check a few rows against the portal before dropping the file into the shared drive. The run history keeps the timestamp and the task version, which matters when someone asks where a number came from.
​
## Hot takes

| Topic | Hot take |
| --- | --- |
| Recording | worth learning early |
| Selectors | best kept tight and specific |
| Retries | keep at defaults |
| Scheduling | overrated for ad hoc work |
| Run logs | read them every time |

## Closing question

> Q: What would you tell someone starting with Multi On today?

Turn on confirmation prompts for any step that submits a form. It feels slow for the first week, but you catch bad mappings before they hit a live portal. I kept it on for a month and it saved me at least two incorrect quote submissions.
​
## Notes

Multi On is a product of its respective vendor, referenced here for identification only. Automation behavior can differ between site versions and browser updates; verify task results before relying on them.

<!-- m:f60f36f0d5 -->
