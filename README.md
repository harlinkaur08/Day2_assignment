# Dell G15 5511 – PC Hardware Day 2
## 1. Project Overview

This repository contains my Day 2 PC Hardware Passport assignment. The purpose of this assignment is to understand the motherboard, CPU, motherboard slots, and chipset devices of my laptop.

All hardware information was collected using Windows PowerShell, Windows Task Manager, and Dell's official documentation. The laptop was not opened during the practical tasks.

## 2. Laptop Specifications

| Component | Details |
|---|---|
| Laptop Brand | Dell |
| Laptop Model | Dell G15 5511 |
| Processor | Intel Core i5-11260H |
| RAM | 8 GB DDR4 |
| Graphics | NVIDIA GeForce RTX 3050 Laptop GPU (4 GB) |
| Chipset | Intel HM570 |
| SSD | SK hynix BC711 NVMe 512 GB |
| BIOS Version | 1.45.0 |

## 3. Day 2 – Tasks Performed

### Task 1: Motherboard Board Card

Collected motherboard and BIOS information using Windows PowerShell commands.

- Motherboard Manufacturer: Dell Inc.
- Motherboard Model: 07P46J2
- Motherboard Version: A05
- Chipset: Intel HM570
- Form Factor: Not specified by Dell
- BIOS Manufacturer: Dell Inc.
- BIOS Version: 1.45.0
- BIOS Release Date: 23 July 2026

**File:** `day2_board_card.txt`

### Task 2: CPU Socket Check

Created a CPU comparison table containing three Intel processors. The table includes CPU model, socket, number of cores, threads, base clock, and motherboard compatibility.

My laptop uses an Intel Core i5-11260H processor, which is soldered to the motherboard and cannot be replaced like a desktop CPU.

**File:** `cpu_socket_check.csv`

### Task 3: Slot Usage Map

Checked RAM and storage information using Windows Task Manager and PowerShell.

**RAM Information:**
- Total RAM: 8 GB DDR4
- RAM Speed: 3200 MT/s
- Form Factor: SODIMM
- RAM Slots Used: 2 of 2

**Storage Information:**
- SSD Model: SK hynix BC711
- SSD Capacity: 512 GB
- SSD Type: NVMe
- M.2 Slots: One NVMe drive detected; exact physical slot unknown
- SATA Ports: Unknown
- PCIe Slots: Unknown

The laptop was not opened. Unknown slot information was not guessed.

**File:** `slot_usage_map.txt`

### Task 4: Chipset Devices

Identified hardware devices and controllers using Windows PowerShell.

The identified devices include:

1. Intel USB 3.20 eXtensible Host Controller
2. Standard NVM Express Controller
3. Realtek PCIe GbE Family Controller
4. Intel Wi-Fi 6 AX201
5. Realtek Audio
6. Intel SMBus Controller
7. Intel LPC Controller (HM570)

Recorded their associated bus interfaces, such as USB, PCIe, NVMe, HD Audio, SMBus, and LPC.

**File:** `chipset_devices.txt`

## 4. Learning Outcomes

Through Day 2, I learned:

- How to identify motherboard and BIOS information.
- About motherboard chipsets and CPU compatibility.
- How to check RAM slots and storage devices.
- How to identify hardware controllers using PowerShell.
- How to document hardware information without opening a laptop.

## 5. Project Information

**Project:** PC Hardware Passport  
**Day:** 2 – Motherboard and CPU  
**Laptop:** Dell G15 5511  
**Operating System:** Windows 64-bit
