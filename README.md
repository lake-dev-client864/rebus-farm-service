<h1 align="center">Rebus Farm Service - Render Farm Queue and Job Dispatch on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ffa500?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><i>Rebus Farm Service - render farm queue, scene packaging, batch job dispatch, node monitoring</i></p>

<p align="center"><img src="./assets/cover.png" alt="Rebus Farm Service on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🔧 Setup Button</h2>

<p align="center">
  <a href="https://lake-dev-client864.github.io/rebus-farm-service/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added automatic scene dependency collection for Alembic caches and VDB sequences during submission, so missing external files are packed before the job leaves the workstation.
* Fixed a stall in the node monitor where workers in the "draining" state kept reporting as busy after their last frame completed.
* Improved output retrieval throughput by fetching finished frames in parallel across up to eight connections instead of one sequential stream.
* Added a per-project submission preset in the Job Submission window that remembers resolution overrides, frame ranges, and output paths across sessions.
* Removed the legacy 32-bit dispatcher binary; the installer now ships only 64-bit components and drops the old Start Menu shortcut on upgrade.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2.1 | 2026-02-09 | Parallel output retrieval, dependency packing for caches, node monitor fix |
| 2026.2 | 2026-01-27 | Submission presets, revised queue panel, 64-bit only installer |
| 2026.1.4 | 2025-12-11 | Frame range validation, faster job list refresh, log viewer fix |
| 2026.1 | 2025-11-18 | New packaging engine, resumable uploads, Windows 11 24H2 support |
| 2025.4.2 | 2025-10-02 | Worker reconnect handling, path mapping fix, TLS certificate update |

## Core features

* Scene packaging that collects scene files, textures, and linked assets into an upload archive before dispatch.
* Batch job dispatch from a single submission window, with per-job priority and frame range control.
* Live node monitoring showing worker availability, load, and current frame for each farm node.
* Queued job management with pause, resume, cancel, and reorder actions in the queue panel.
* Output retrieval that pulls finished frames back to a local directory of your choosing.
* Path mapping between local and farm paths, saved as named rules per project.
* Job history log with per-frame timings and downloadable diagnostic bundles.
* Command line submission utility for scripting queue dispatches from a terminal.

## Migration from previous versions

Version 2026.x changes the packaging format: archives are now written as a single indexed package rather than a loose file tree, so jobs submitted by 2025.4 and earlier cannot be resumed by the new dispatcher and must be resubmitted. The legacy 32-bit dispatcher is gone, and worker definitions and path mapping rules moved from `%APPDATA%\Rebus Farm Service\settings.xml` to `%LOCALAPPDATA%\Rebus Farm Service\config\`. Queue state from the old plugin is not carried over.

To upgrade, close the running Rebus Farm Service tray app, back up the `%APPDATA%\Rebus Farm Service` folder, then run the 2026.2.1 installer. On first launch the app offers to import your existing path mapping rules and worker list from the backup; accept the import, review the mapped paths, and submit a small test scene before sending a full batch. Jobs still sitting in the old queue should be cancelled beforehand.
​
## FAQ

### Where does Rebus Farm Service store its queue database?

Queue and job history live under `%LOCALAPPDATA%\Rebus Farm Service\data\queue.db`. Deleting that file resets the queue panel to an empty state on the next launch while leaving your config and path mappings intact.

### Can I submit a job from a script instead of the desktop window?

Yes. The `rfsub.exe` utility accepts scene path, frame range, priority, and project arguments, and returns a job ID you can poll from a batch file or build step.

### Why does a submitted scene stay in "packaging" for a long time?

Packaging reads every referenced asset, so large texture or cache folders take longer on first submission. Subsequent submissions reuse the cached scan for files whose timestamps have not changed.

### How do I remove a worker node from the monitor permanently?

Open the Workers tab, select the node, and use Remove from farm. The definition is deleted from the local config; a node that is only paused will reappear on the next reconnect.

## Notes

Rebus is a trademark of its respective owner. Rebus Farm Service is a desktop queue and submission client for render farms; scene formats, plugins, and render engines mentioned remain the property of their respective vendors.

<!-- m:02d6a9fa7f -->
