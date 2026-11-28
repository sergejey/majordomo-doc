---
title: General Settings
weight: 38
---

Location: **Control Panel &rarr; Settings &rarr; General Settings**

The section consists of several subsections; the main information about them is given below.

## General

**Computer's name** — the name on behalf of which the system communicates with the user. By default, the name Alice is used (*note:* not related to Yandex Alice—the MajorDoMo project with this main character appeared long before Yandex released its voice assistant of the same name).

**Homepage layout** — the default user interface (see the [Start Screen](../ui/config-index/) section for details)

**Language** — interface language (the system automatically restarts when changed)

**Time zone** — time zone (the system automatically restarts when changed)

**Play sound signal before speaking** — whether to play an announcement sound (ding-dong)—relevant when an audio interface is connected directly to the server and a speech synthesis module is installed

**Color theme** — the main color scheme of the user interface (dark/light)

## System

**Database save period (history data), minutes** — the period for saving the database of property value history to disk (relevant when the database is stored in memory)

**Database save period (main data), minutes** — the period for saving the system state database to disk (relevant when the database is stored in memory)

**Path to DebMes logs** — the path to the folder where system logs are stored (by default ./cms/debmes)

**Disable logging (DebMes)** — an option to completely disable platform logging

## Behavior

**NobodyHome mode activation timeout (minutes)** — the period of inactivity after which the system switches to "Nobody Home" mode (see [Operating Modes](../config-modes/))

## Handlers

This section lets you specify additional code that will run during certain system actions ("before" or "after" the action).

Handlers "subscribed" to system events are also available here (see [System Events](../../integration/integration-events/)).

## Backup

**Path to store backup** — the path to the folder where automatic backups are stored (created daily; by default ./backup/)

## CodeEditor

Settings for the built-in code editor.
