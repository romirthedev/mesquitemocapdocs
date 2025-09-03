# System Architecture

## Technical Overview

This is the high-level overview of the technical implementation of this project.

### Architecture Diagram

![Architecture Diagram](images/architecture_diagram.png)

The breakdown of this system is as follows:

*   Seeds (or sensors) are coded in Arduino to: connect to Wifi, connect to a websocket and pass data.
*   This data is passed to a router that acts as the server to capture this data.
*   Router passes this data to the Raspberry Pi.
*   A Raspberry Pi acts as a web socket and reads all the information from the watches and will send information through the serial port for aggregation.
*   This data is outputted to the computer via serial, and then using JavaScript, watches are then assigned to their respective limbs (see sample below).
*   The model outputs movement.

### Pod Structure

1.  **Seeds (TTGO T-Watch)**: Each TTGO T-Watch with a bno08x chip acts as a "Seed." These individual units are responsible for capturing raw inertial data (e.g., acceleration, angular velocity, magnetic field) from a specific body part. They process this raw data into meaningful motion information (e.g., quaternions or Euler angles) and transmit it wirelessly.

2.  **Pods (Full Mocap Suit)**: A "Pod" is formed by combining multiple Seeds into a complete motion capture suit. The Seeds within a Pod transmit their data to a central point, often a local Wi-Fi network. This aggregation allows for the reconstruction of the full body's movement.

3.  **Tree (Multiple Suits Aggregation)**: The "Tree" represents the highest level of aggregation, typically managed by a Raspberry Pi. The Raspberry Pi collects data from one or more Pods over the local network. It then processes, synchronizes, and potentially streams this aggregated motion data to other applications or recording software. This architecture ensures scalability and efficient data handling for single or multi-person motion capture scenarios.