# Factory Sim Auto Assembly Plant Package

**Part 2 of 2: the Fuuz package.** It installs into your Fuuz tenant and connects it to the **Automotive assembly plant (MQTT)**
simulator (`mqtt-auto-plant`), which is [Part 1, Factory Sim Auto Assembly Plant](https://marketplace.fuuz.com/apps/factory-sim-auto-assembly-plant) and runs in Docker on your own computer.

A vehicle assembly plant feeding a UNS and Sparkplug B from its own broker. An OEM-style Unified Namespace with andon, line states and VINs.

The package adds 1 device, 2 device subscriptions, 3 data flows and 1 screen to your tenant, bound to the device gateway the
[Factory Simulation Suite](https://marketplace.fuuz.com/apps/factory-simulation-suite) installs and pairs as `sims-gateway`.

## Install

1. Install the Factory Simulation Suite once ([how](https://github.com/Fuuz-Deployment/factory-simulation-suite#install)): its installer for Windows, macOS or Linux sets up
   Docker, the launch panel and the shared Fuuz device gateway.
2. Install the simulator, [Factory Sim Auto Assembly Plant](https://marketplace.fuuz.com/apps/factory-sim-auto-assembly-plant): in the launch panel at http://localhost:7990 click
   **Install** on it, or pick it in the installer's list.
3. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
4. Install this package into the same tenant from the Fuuz Marketplace, or import
   [Plant Sim Auto Assembly Plant@1.1.2.fuuz](Plant%20Sim%20Auto%20Assembly%20Plant@1.1.2.fuuz) from this repo.
5. Give yourself the **Plant Simulators** role, then open **Auto Assembly Plant Dashboard**. The simulator's own page (from the launch panel) walks
   through the same steps under **Connect to Fuuz**.

## What's inside

- Devices: simsAutoPlantMqtt
- Screens: Plant Sim Auto Assembly Plant Dashboard
- Routes: Auto Assembly Plant Dashboard
- Data flows: simsDeviceDashboard, simsNativeSeed, simsAutoPlantMqttLive
- Roles: Plant Simulators
- Device subscriptions: 2

Version 1.1.2. Built in [fuuz-plant-sim](https://github.com/Fuuz-Deployment/fuuz-plant-sim). For development, demos
and training, not for production use.
