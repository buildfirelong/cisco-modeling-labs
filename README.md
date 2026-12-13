<h1 align="center">Cisco Modeling Labs - Virtual Network Simulation Client for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-3fb950?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Cisco Modeling Labs - network simulation, virtual lab topologies, Windows client, network configuration testing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cisco Modeling Labs on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Windows Setup Button</h2>
​
<p align="center">
  <a href="https://buildfirelong.github.io/cisco-modeling-labs/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Cisco Modeling Labs

Cisco Modeling Labs is Cisco's network simulation platform for designing and testing network topologies in a virtual environment. It combines a server component with a Windows client for building labs, running configurations, and validating designs before production deployment.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (version 1909) | Windows 11 64-bit |
| CPU | 4 cores with virtualization support | 8 cores or higher |
| RAM | 16 GB | 32 GB or higher |
| Network | 1 Gbps Ethernet adapter | 1 Gbps or faster, dedicated NIC |
| Storage | 100 GB free SSD space | 500 GB free SSD space |
| Client | CML Workbench 2.x | Latest CML Workbench release |

## Recipes

### Recipe 1: Import a topology file into a new lab

Load an existing YAML topology so you can modify and run it locally.

1. Open CML Workbench and sign in to your controller.
2. Click **File > Import** and select the topology `.yaml` file.
3. Choose a target workbench and confirm the node mapping.
4. Click **Import** and wait for nodes to render on the canvas.

**Gotcha:** Topologies exported from a newer CML version may fail schema validation on older controllers.

### Recipe 2: Add and wire a router node

Place a virtual router and connect it to your existing lab devices.

1. Drag a router model from the **Node Palette** onto the canvas.
2. Double-click the node to set its name and image version.
3. Use the **Link** tool to draw a cable to a neighboring interface.
4. Right-click the link and pick the correct interface pair.

**Gotcha:** A node with no image assigned will not start until you select one from the node properties dialog.

### Recipe 3: Start a lab and capture console output

Boot all nodes and open a device console for configuration.

1. Click **Lab > Start Lab** and watch node status indicators.
2. Wait for all nodes to report **BOOTED** in the status column.
3. Right-click a node and choose **Console** to open the terminal.
4. Log in and apply your configuration commands.

**Gotcha:** Starting too many nodes at once can exhaust RAM; stagger starts on smaller hosts.

### Recipe 4: Connect a lab to an external network
​
Bridge a lab node to your physical network for outbound connectivity.

1. Open **Lab > Settings** and enable **External Connector**.
2. Add a System Bridge interface on the controller host.
3. Attach a lab node interface to the external connector.
4. Verify reachability with a ping from the node console.

**Gotcha:** The external bridge must exist on the controller OS before the lab can use it.

### Recipe 5: Snapshot a running lab state

Save the full lab state so you can restore it later.

1. Confirm all nodes are running in the desired state.
2. Click **Lab > Snapshot > Create Snapshot**.
3. Enter a name and optional description, then confirm.
4. Restore later via **Lab > Snapshot > Restore**.

**Gotcha:** Snapshots capture node state, not external connector traffic, so bridged links reset on restore.

### Recipe 6: Export a lab for sharing

Package your topology for another CML user.

1. Open **File > Export** and choose **Topology and Images**.
2. Select the nodes to include and pick the output folder.
3. Save the generated `.yaml` bundle.
4. Share the bundle with your team for import.

**Gotcha:** Image exports can be large; strip unused node images to keep the bundle manageable.

## FAQ

### Can I run CML Workbench without a controller?

No. Workbench is a client that connects to a CML controller instance. You need the controller reachable over the network before the client can manage labs.

### How many virtual nodes can a single lab contain?

The limit depends on controller resources, not the Windows client. RAM and CPU on the controller host determine how many nodes boot reliably at once.

### Does the Windows client support multiple controllers?

Yes. Workbench lets you register several controller endpoints and switch between them from the login screen or the workspace selector.

### Can I use my own Cisco IOS images in a lab?

Only images licensed and imported into the controller are available. Workbench shows the image list the controller provides and cannot add images on its own.

## Notes

Cisco Modeling Labs is a product of Cisco Systems, Inc. Cisco, IOS, and Modeling Labs are trademarks of Cisco Systems, Inc. or its affiliates. This page is an independent reference for Windows users and is not affiliated with or endorsed by Cisco.

<!-- m:ca90d55b64 -->

