# FaceRec Unity Project

## Overview

Welcome to the FaceRec project! This is a Unity-based application designed for face recognition tasks. The project is fully integrated with Unity's ecosystem, utilizing various packages for version control, UI, and scripting. It serves as a robust starting point for developing and managing a computer vision project within Unity.

This document provides all the necessary information to get the project up and running, understand its structure, and follow the established development workflow.

## Requirements

*   **Unity Editor**: A version of Unity compatible with the project's packages (likely 2018.4 or newer, based on the included packages).
*   **Unity Version Control (Plastic SCM)**: The project is configured to use Unity's built-in version control system. While you can use other clients, the workflow is optimized for UVCS.

## Project Setup

1.  **Clone the Repository**: Use your Unity Version Control client to clone the repository to your local machine.
2.  **Add to Unity Hub**: Add the cloned project folder to your Unity Hub.
3.  **Open the Project**: Open the project in the Unity Editor. The editor will automatically resolve and import all the required packages listed in the project manifest. This might take a few minutes on the first launch.

## Key Packages & Features

This project leverages several key Unity packages:

*   **Unity Version Control (`com.unity.collab-proxy`)**: This is the core of the project's source control. All assets and code are managed through UVCS, which provides powerful branching, merging, and visual history tools. [1]
*   **TextMesh Pro (`com.unity.textmeshpro`)**: Used for all advanced text rendering. The project includes custom editor utilities to help manage and convert TextMesh Pro assets, especially when upgrading. [2]
*   **Live Capture (`com.unity.live-capture`)**: Provides tools for capturing video and other data within the editor. The project is pre-configured with user settings to connect to a capture server on port 9000.
*   **Visual Scripting (`com.unity.visualscripting`)**: Allows for creating logic using a node-based visual editor, which can work alongside traditional C# scripting.
*   **Settings Manager (`com.unity.settings-manager`)**: A framework for creating and managing persistent settings for both the user (local preferences) and the project (shared settings). [5]

## How to Use the Project

1.  **Open the Main Scene**: Navigate to the `Assets/Scenes` folder in the Project window and open the main scene to begin.
2.  **Live Capture Connection**: The Live Capture functionality is configured in `UserSettings/LiveCapture/ConnectionManager.asset` to automatically connect to a server on port `9000` when you enter Play mode.
3.  **Explore and Run**: Press the Play button in the editor to run the face recognition application.

## Version Control Workflow

This project is built around a streamlined workflow using Unity Version Control. Here are the basics based on the in-editor help guides: [1]

### Updating Your Workspace

To get the latest changes from the repository, navigate to the Unity Version Control window and click **Update workspace**. This is equivalent to a `pull` or `checkout` in other systems. [1]

### Checking In Changes

The **Pending Changes** view is your primary tool for committing work.
*   It automatically detects new, modified, moved, and deleted files.
*   Files not yet under version control are marked as "Private". You can right-click them to **Add to source control** or **Add to ignored**.
*   Always write a clear and descriptive comment before clicking **Check in**. [1]

### Branching and Merging

*   **Branch Explorer**: Use the Branch Explorer for a visual representation of the project's history. You can create new branches, diff changes, and initiate merges directly from this view.
*   **Task-Based Branching**: It is recommended to create a new branch for each new task or feature. This keeps the `main` branch clean and makes code reviews easier. [1]

## Project-Specific Utilities

This project contains custom tools to aid development, found under the `Window > TextMeshPro` menu in the editor. [2]

*   **Project Text Spacing Conversion Tool**: A utility to convert character, word, line, and paragraph spacing values after upgrading TextMeshPro.
*   **Project Files GUID Remapping Tool**: A tool to scan the project and remap asset GUIDs, which is essential for ensuring project integrity after a major package update.

