# AZ-104 | Microsoft Azure Administration Labs

A consolidated portfolio of hands-on Microsoft Azure projects covering hybrid identity, virtual-machine infrastructure, enterprise networking, and security.

The repository is organized by project so each lab can be explored independently. Original project documentation and evidence links have been retained, and the network topology diagram and generated image are stored directly in this repository.

## Projects

| Folder | Project | Main skills demonstrated |
|---|---|---|
| [01 – Hybrid Identity & Entra Sync](./01-Hybrid-Identity-Entra-ID-Sync/) | Hybrid identity implementation and synchronization | Active Directory, Microsoft Entra Connect Sync, Cloud Sync Agent, PHS, Seamless SSO, staging mode, troubleshooting |
| [02 – Azure 2-Tier Infrastructure](./02-Azure-2-Tier-Infrastructure-Web-DB/) | Web and database server deployment | VNet, subnetting, NSG, Windows Server VMs, IIS, managed data disks, Azure Files, private connectivity |
| [03 – Enterprise Networking & Security](./03-Azure-Enterprise-Networking-Security/) | Hub-and-spoke enterprise network architecture | VNet peering, Azure Firewall, Application Gateway WAF, Bastion, NSG, ASG, Load Balancer, Private Endpoint, Private DNS |

## Project structure

```text
AZ-104/
├── 01-Hybrid-Identity-Entra-ID-Sync/
│   ├── README.md
│   └── Code_Generated_Image.png
├── 02-Azure-2-Tier-Infrastructure-Web-DB/
│   └── README.md
└── 03-Azure-Enterprise-Networking-Security/
    ├── README.md
    └── azure-network-topology.svg
```

## How to use this repository

1. Open the project folder you want to review.
2. Read its README for the objective, environment, implementation notes, and evidence.
3. Use the included topology or image assets alongside the relevant documentation.

## Notes

- The individual project READMEs are retained from their source repositories to preserve their original explanations and evidence references.
- The enterprise networking topology SVG and the generated PNG asset are included as repository files.
- The Cisco Packet Tracer / CCNA **Enterprise-Network-Simulation** project remains separate from this Azure portfolio.

## Author

**Khaled Ashraf**  
Aspiring Cloud & DevOps Engineer
