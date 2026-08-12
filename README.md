# Azure VNet Peering and SMB File Sharing

## Project Overview

This project demonstrates how to configure Azure Virtual Network (VNet) peering and then use Windows SMB file sharing between virtual machines connected through private networking.

The setup includes:

- Two Azure VNets
- Peering between them
- Virtual machines placed in separate subnets
- Connectivity validation using private IP communication
- SMB shared folder access across the peered network

---

## Objectives

- Create and configure Azure VNets with valid address spaces
- Configure VNet peering between the networks
- Deploy Windows virtual machines in different subnets
- Verify communication between the VMs over the private Azure network
- Share a folder using SMB and access it from another VM
- Capture screenshots as evidence of the deployment and validation steps

---

## Architecture

```text
Azure Subscription
   |
   |-- VNet1 (10.0.0.0/16)
   |      |-- Subnet: default (10.0.0.0/24)
   |      |-- VM1
   |
   |-- VNet2 (10.1.0.0/16)
          |-- Subnet: default1 (10.1.0.0/24)
          |-- VM2

        VNet Peering: VNet1 <-> VNet2
```

Once peering is enabled, resources in one VNet can communicate securely with resources in another VNet over Azure's private backbone.

---

## Implementation Steps

### 1. Create the Azure VNet and address spaces

A VNet was created with the required address space and subnet layout. The VNet configuration was validated before deployment.

### 2. Deploy the virtual machines

Two Windows virtual machines were created and placed in different subnets so they could demonstrate cross-network communication.

### 3. Configure VNet peering

VNet peering was enabled between the two VNets. The peer configuration was checked in the Azure portal to confirm the connection was active.

### 4. Validate connectivity

The VMs were tested using private network connectivity to confirm they could communicate across the peered VNets.

### 5. Configure SMB file sharing

A shared folder was created on one VM and configured as a Windows network share so the other VM could access it over the private network.

---

## Screenshots

### VNet peering list

![Peerings List](screenshots/1_peerings_list.png)

### Add peering form

![Add Peering Form](screenshots/2_add_peering_form.png)

### Virtual machines overview

![Virtual Machines](screenshots/3_virtual_machines.png)

### Subnet configuration

![Subnets](screenshots/4_subnets.png)

### Create VNet address space

![Create VNet Address Space](screenshots/5_create_vnet_address_space.png)

### Proof / final validation

![Proof Screenshot](screenshots/proof_edited.png)

---

## Notes

- This exercise demonstrates private communication between Azure resources without exposing them to the public internet.
- SMB networking is used for file sharing and data access between machines over the Azure network.
- VNet peering enables direct private connectivity between VNets in the same Azure region, subject to proper networking configuration.

---

## Project Files

- `README.md`
- `screenshots/`
  - `1_peerings_list.png`
  - `2_add_peering_form.png`
  - `3_virtual_machines.png`
  - `4_subnets.png`
  - `5_create_vnet_address_space.png`
  - `proof_edited.png`
