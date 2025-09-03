# Setup Guide

Setting up your Mesquite Mocap system involves a few key steps, from hardware preparation to network configuration and software setup. This guide will walk you through the process.

## 1. Soldering Instructions (for TTGO T-Watch and BNO08x)

*(Refer to the Mesquite Mocap GitHub repository for detailed visual guides and specific pinout diagrams. This section provides a general overview.)*

If your TTGO T-Watch and BNO08x chip are not pre-assembled, you will need to solder them together. Ensure you have basic soldering equipment (soldering iron, solder, flux, desoldering braid if needed) and follow these general steps:

1.  **Identify Pins**: Carefully identify the necessary pins on both the TTGO T-Watch and the BNO08x breakout board (typically I2C communication pins: SDA, SCL, VCC, GND).
2.  **Prepare Wires**: Cut short lengths of thin, insulated wire. Strip a small amount of insulation from each end.
3.  **Tin Wires and Pads**: Apply a small amount of solder to the exposed wire ends and the corresponding pads on both boards. This helps create a strong connection.
4.  **Solder Connections**: Carefully solder each wire from the BNO08x to its corresponding pin on the TTGO T-Watch. Double-check your connections to ensure correct polarity and pin alignment.
5.  **Test Continuity**: After soldering, use a multimeter to test for continuity between the soldered joints and to check for any short circuits.

## 2. Network Setup

Mesquite Mocap relies on a local Wi-Fi network for communication between your Seeds (TTGO T-Watches) and the Tree (Raspberry Pi).

1.  **Dedicated Router (Recommended)**: For best performance and to avoid interference with your main home network, it is highly recommended to set up a dedicated Wi-Fi router for your Mesquite Mocap system. This router does not need internet access.
2.  **Configure Router**: Access your router's administration page (usually via a web browser at an IP like `192.168.1.1` or `192.168.0.1`).
    *   Set a unique SSID (network name) and a strong password.
    *   Note down the router's IP address and subnet mask.
3.  **Connect Raspberry Pi**: Connect your Raspberry Pi to this dedicated Wi-Fi network.
4.  **Configure TTGO T-Watches**: The firmware on your TTGO T-Watches will need to be configured with the SSID and password of this network. This is typically done during the firmware flashing process (see Software Usage).

## 3. Raspberry Pi Aggregation Steps

The Raspberry Pi acts as the central hub for collecting and processing data from your Seeds/Pods.

1.  **Install Operating System**: Install a suitable operating system on your Raspberry Pi (e.g., Raspberry Pi OS Lite for a headless setup). You can use Raspberry Pi Imager for this.
2.  **Enable SSH**: For headless operation, enable SSH on your Raspberry Pi to access it remotely from your computer.
3.  **Install Dependencies**: Install necessary software dependencies on the Raspberry Pi. This will typically include Python and any specific libraries required by the Mesquite Mocap aggregation software. *(Refer to the Mesquite Mocap GitHub repository for a `requirements.txt` or similar list of dependencies and installation commands.)*
    ```bash
    sudo apt update
    sudo apt install python3 python3-pip
    # Example: pip install required_library
    ```
4.  **Clone Mesquite Mocap Repository**: Clone the Mesquite Mocap repository to your Raspberry Pi:
    ```bash
    git clone https://github.com/your-github-username/mesquite-mocap.git
    cd mesquite-mocap
    ```
5.  **Run Aggregation Software**: Navigate to the appropriate directory within the cloned repository and run the aggregation script. *(The exact command will depend on the project's structure, e.g., `python3 main.py` or `node index.js`)*
    ```bash
    # Example command to start the aggregation server
    python3 path/to/your/aggregation_script.py
    ```

This setup will create a robust local network for your motion capture system, allowing your Seeds to stream data to the Raspberry Pi for processing and further use.