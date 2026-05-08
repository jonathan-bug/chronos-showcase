# Chronos: Temporal Logic Engine
This repository serves as a documentation and feature showcase for **Chronos**. The source code is private, but its functionality and capabilities are detailed below.

## Table of Contents
* [Overview](#overview)
* [Features](#features)
* [Data Structure](#data-structure)
* [Preview](#preview)
* [Live Demo](#live-demo)

## Overview
**Chronos** is a scheduling engine built to automate project timelines. Starting from a single date, the engine calculates and renders an entire project structure.

Its strength lies in its propagation system: users can adjust multiple variables and then trigger a complete recalculation and re-draw of the downstream timeline with a single action.

## Features
* **Hierarchical Management**: 1-level nesting support, allowing main activities and sub-activities.
* **Manual Trigger Processing**: Recalculate and draw when needed.
* **Precision Day-Based Engine**: Operates exclusively in integer-based day units to ensure total consistency.
* **Temporal Offsets (Lead/Lag)**: Flexibility to manually advance or delay, any activity by *n* days without breaking the automated flow.
* **Data Persistence**: Seamless **JSON** import and export functionality to save and load project states.
* **Visual Export**: Integrated with **dom-to-image** to export the rendered schedule into high-quality images for quick reporting.

## Data Structure
The engine processes a structured JSON format, allowing for full portability and easy state recovery:
```json
{
  "config": {
    "config_begin": "2026-05-03",
    "config_activity": "Activity",
    "config_sub": "Sub activity",
    "config_time": "Weeks",
    "config_date": "Date",
    "config_header": "Week",
    "config_total_time": "21",
    "config_activity_time": "7"
  },
  "tasks": [
    {
      "task": "Phase 1: Design",
      "time": "5",
      "move": "0",
      "subTasks": [
        {
          "task": "UI Mockups",
          "time": "3",
          "move": "0"
        },
        {
          "task": "Client Review",
          "time": "2",
          "move": "2"
        }
      ]
    }
  ]
}
```

## Preview
Below is a visual representation of how **Chronos** renders the task hierarchy and temporal distribution based on the JSON configuration.

![Schedule Demo](media/chronos.png)

## Live Demo
You can launch the functional interface:

**[Launch Chronos Live Demo](https://chronos-js.vercel.app)**