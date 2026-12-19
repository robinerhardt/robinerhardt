![Cloud, platforms and automation](assets/homelab.svg)

I build smart home hardware with ESPHome, maintain a Bluetooth integration for Home Assistant and automate storage replication in my homelab.

## ![Selected projects](assets/lab.svg)

### InkPlot · Handwriting and pen plotting

I build [InkPlot](https://github.com/robinerhardt/inkplot), a self-hosted web app that turns text into pen strokes using a personal handwriting profile. The editor, simulation and G-code export share the same geometry pipeline. InkPlot supports German, English and Japanese writing, with guided calibration and a Moonraker connection for Klipper printers.

### TrueNAS · Replication orchestration

I automate replication with TrueNAS. My focus is on coordinating backup jobs, making failures easy to spot and testing how automation behaves when a run is interrupted.

### Smart home · Bluetooth device integration

I maintain a [Home Assistant integration fork](https://github.com/robinerhardt/ha-switchbot-enhanced) that controls a SwitchBot display alongside the official integration.

The tricky part was keeping the forecast fresh without sending the same data over Bluetooth on every display rotation. Just before the weather screen appears, the integration reads the latest Home Assistant values and sends only changes since the last confirmed update.

### ESPHome · Standing desk retrofit

I retrofitted my motorized standing desk with ESPHome so I can control its height through Home Assistant. The project brought together embedded firmware, hardware integration and home automation.

## ![Technical Focus](assets/experience.svg)

**Cloud & Platform Engineering**<br>
At work, I use Kubernetes and Red Hat OpenShift and explore how to migrate virtual machines between environments.

**Infrastructure & Automation**<br>
In my homelab, I write Bash scripts to coordinate TrueNAS replication jobs and report failures.

**Embedded Systems & IoT**<br>
I use ESPHome to connect hardware to Home Assistant and Bluetooth Low Energy to communicate with devices.

**Open Source**<br>
I maintain a Home Assistant integration fork and package tools for Home Assistant OS.

## ![Learning](assets/education.svg)

I study business information systems with a focus on application management. I’m particularly interested in what happens after an application goes live, from routine maintenance to recovery when something breaks.

[Browse my public repositories →](https://github.com/robinerhardt?tab=repositories)
