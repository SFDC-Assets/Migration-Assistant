<div align="center">

<img src="docs/images/app-icon.png" alt="Migration Assistant app icon" width="128" height="128">

# Migration Assistant

**An AI-assisted desktop workspace for Salesforce metadata and data migrations.**

![Platform: macOS Apple Silicon](https://img.shields.io/badge/platform-macOS%20(Apple%20silicon)-lightgrey)
![macOS 13+](https://img.shields.io/badge/macOS-13%2B-blue)

</div>

Migration Assistant is a Mac desktop app that helps you plan, map and run Salesforce migrations from one place. It has two workspaces, chosen from a single landing page:

- **Studio (Metadata Studio)** for Salesforce metadata migrations. Retrieve read-only snapshots of your source and target orgs, extract features, check feature parity, map data, and review the generated output before anything is deployed. An AI assistant works alongside you in every project.
- **ETL (Data Studio)** for data migrations. Define connections, bundles and cohorts, build mapping specs and plans, and run and monitor migration jobs with Hop pipelines and local tools.

> **Availability:** Migration Assistant is currently available for **macOS on Apple silicon** (M1 or later).

> **A note on naming:** **Studio** and **Metadata Studio** are used interchangeably, as are **ETL** and **Data Studio**. This guide uses **Studio** and **ETL**.

<p align="center">
  <img src="docs/images/launcher.png" alt="Migration Assistant landing page with Studio and ETL workspace tiles" width="800">
</p>

## Contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Open the app for the first time](#open-the-app-for-the-first-time)
- [Choose a workspace](#choose-a-workspace)
- [Documentation](#documentation)
- [Contribute Skills and Kits](#contribute-skills-and-kits)

## Features

### Studio (Metadata Studio)

Plan and review Salesforce metadata migrations with your source and target orgs side by side. Snapshots are read-only, so exploring never changes an org.

<p align="center">
  <img src="docs/images/studio.png" alt="Studio workspace showing source and target metadata snapshots with component counts by family" width="800">
</p>

### ETL (Data Studio)

Move data with confidence. Track rows extracted, transformed and uploaded, watch bundles and cohorts progress, and follow each job from queued to complete.

<p align="center">
  <img src="docs/images/etl.png" alt="ETL workspace showing a project overview with migration metrics, connections, bundles and active jobs" width="800">
</p>

## Prerequisites

Before you install Migration Assistant, make sure that you have:

- An Apple silicon Mac (M1 or later) running macOS 13 or later.
- To connect Salesforce orgs, a connected app or external client app in each org that you want to connect, or the [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli) installed.
- An Anthropic API key, or the API key for your AI gateway, for Studio.

## Installation

1. Download the installation DMG file (`Migration-Assistant-<version>-arm64.dmg`) from the [latest release](https://github.com/SFDC-Assets/Migration-Assistant/releases/latest).
2. Open the downloaded DMG file.
3. When prompted, drag the Migration Assistant app to the **Applications** folder.

   <p align="center">
     <img src="docs/images/dmg-installer.png" alt="The installer window: drag Migration Assistant to the Applications folder" width="600">
   </p>

4. Open the **Applications** folder, and then open **Migration Assistant**.

> [!NOTE]
> Always open the app from the Applications folder, not from the DMG.

## Open the app for the first time

If macOS blocks the app when you first open it, allow it in System Settings. You only need to do this once.

1. Open **System Settings** and select **Privacy & Security**.
2. Scroll to the message about Migration Assistant and click **Open Anyway**.
3. Confirm that you want to open the app.

   <p align="center">
     <img src="docs/images/open-anyway.png" alt="Privacy & Security settings with the blocked Migration Assistant Studio message and the Open Anyway button" width="600">
   </p>

## Choose a workspace

When Migration Assistant starts, pick the workspace you want: **Studio (Metadata Studio)** for metadata migrations or **ETL (Data Studio)** for data migrations. To switch, return to the landing page with the home button at the top left.

## Documentation

For setup details, workflows and troubleshooting, read the [Migration Assistant manual](docs/Migration-Assistant-Manual.pdf).

## Contribute Skills and Kits

This repository distributes the app and does not accept contributions. If you want to help improve Migration Assistant, you can share **Skills** and **Kits**, which teach the assistant how to handle a specific migration, in the open-source [Migration-Assistant-Kits](https://github.com/salesforce/Migration-Assistant-Kits) repository. It explains the package format and how to open a pull request.
