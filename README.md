# VMware NSX Network Architecture & Packet Flow Simulator

A self-contained, interactive browser-based lab for learning core VMware NSX concepts:
- **Transport Zone (TZ)** — `Overlay-TZ` (Geneve) and `VLAN-TZ` (uplinks)
- **Transport Node (TN)** — Host Transport Nodes (`ESXi-1`, `ESXi-2`) and Edge Node (`T0-SR`)
- **Segment (Logical Switch)** — `Seg-Web` (VNI 5001) and `Seg-App` (VNI 5002)
- **Logical Switching** — Local same-host L2 forwarding
- **Logical Routing** — Distributed East-West routing (`T1-DR`) and North-South routing (`T0-SR`)

## How to Use
1. Extract this `.zip` archive anywhere on your computer.
2. Double-click **`nsx_simulator.html`** to open it in any modern browser (Chrome, Edge, Firefox, Safari). No internet connection, server, or dependencies required.
3. Try these lab exercises:
   - **Same-Segment L2 Switching:** Set Source to `Web-VM1` and Destination to `Web-VM2`, then click **Send Packet**.
   - **Cross-Host East-West Routing (Geneve):** Set Source to `Web-VM1` and Destination to `App-VM1`, then click **Step** through each stage.
   - **Transport Zone Failure Simulation:** Uncheck **ESXi-2 in Overlay-TZ** and re-send `Web-VM1 → App-VM1` to observe the packet drop.
   - **North-South Routing:** Send traffic from any VM to `External / Internet (8.8.8.8)`.
