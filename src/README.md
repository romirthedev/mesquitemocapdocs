# Mesquite Mocap Documentation

## Overview

The overall scope of Mesquite Mocap is to make an open-source, low-cost motion capture process using IMU devices and JavaScript. A traditional mocap setup can cost upwards of $100k. Each IMU device starts at $35 dollars. By creating a system of many TTGO T-Watches, we can rig 3D models using motion data. This project is open-source and available for community developers and artists. Anyone can access the code, add to the code, or change it to their needs. All Mesquite Mocap code is under the GNU General Public License.

## Application and Terminology

There are multiple applications for this system: understanding movement, extending movement, and mapping movement to name a few. The uses of this system range depending on user-specified projects. The codebase is meant to be flexible enough to incorporate into a wide variety of applications.

Each Mesquite Mocap system consists of many seeds (the IMU watches) that form a pod (aggregate of watches). When there are systems with multiple mocap suits, then this becomes a tree. Going forward:

*   **A Seed**: Seed is interchangeable with TTGO T-Watch.
*   **A Pod**: A pod is interchangeable with an individual's full mocap suit.
*   **A Tree**: A tree is interchangeable with a system of multiple mocap suits.

## Table of Contents

*   [Terminology](terminology.md)
*   [Hardware](hardware.md)
*   [Architecture](architecture.md)
*   [Setup](setup.md)
*   [Software](software.md)
*   [Applications](applications.md)
*   [License](license.md)