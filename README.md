<h1 align="center">Syncovery 11 Premium - Scheduled File Sync and Backup on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-7e57c2?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Syncovery 11 Premium, folder sync, cloud backup, scheduled jobs, Windows backup</i></p>

<p align="center"><img src="./assets/cover.png" alt="Syncovery 11 Premium on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Setup Assistant</h2>

<p align="center">
  <a href="https://bhatt2003.github.io/syncovery-11-premium/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A sysadmin at a thirteen person design studio, running backups and folder sync across local NAS volumes and cloud storage for six years, mostly keeping project archives and client deliverables in step between machines and offsite targets.

## Opening question

> Q: What does a normal week of Syncovery 11 Premium look like for you?

Most of it is scheduled jobs I set once and check on Fridays. The nightly job mirrors the project drive to the NAS, and a second profile pushes changed folders to cloud storage. Job profiles are where everything lives, and the job log is what I actually read when something looks off.

## On the workflow
​
> Q: How do you start a new sync job?

Duplicate the closest existing profile rather than building from scratch. I open the profile editor, point the left and right paths at the new folders, set the mode to exact mirror, and add a mask so temp files are skipped. Then I run one manual pass before scheduling anything.

> Q: What does the middle of a session look like when a job misbehaves?
​
I watch the job list and open the log pane. Usually it is a locked file or a cloud token that expired. The real-time sync profile handles most day to day changes, so when it stalls I check the sync preview window first to see exactly what it wants to copy or delete before letting it run.

> Q: How do you wrap up and hand things off?

I run a verification pass with the file comparison settings turned on, then export the job log as a report and drop it in the client folder. For archives I enable versioning so deletions in the source do not wipe the backup copy. After that the job just runs on schedule.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Real-time sync | overrated for backups, fine for working folders |
| Versioning | worth enabling on day one |
| Exact mirror | dangerous until you practice with it |
| Job log | the most underused screen in the app |
| Naming profiles | spend the two minutes, future you wins |

## Closing question

> Q: What would you tell someone starting with Syncovery 11 Premium today?

Turn on versioning in the profile before you trust any mirror job, and do one manual run with the sync preview open. Seeing what the job plans to delete before it does it is the habit that saves you. Everything else is a setting you can change later.

## Notes

Syncovery is a product of Super Flexible Software. This page is an independent write-up and is not affiliated with or endorsed by the vendor. Job behavior and version details differ by release, so check the official documentation for your build.

<!-- m:422e758eb0 -->

