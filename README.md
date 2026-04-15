# VPN_AWS
🚀 Built a Production-Level AWS Site-to-Site VPN with High Availability 🔐

Excited to share a hands-on project where I designed and implemented a secure communication system between two networks using AWS and Linux.

💡 What I built:
🔹 Site-to-Site VPN using strongSwan
🔹 Two VPCs simulating On-Premise & AWS Cloud
🔹 Dual IPSec tunnels (High Availability)
🔹 Public EC2 as Customer Gateway
🔹 Private EC2 hosting MySQL Database
🔹 NAT Gateway for private subnet internet access

📡 Architecture Flow:
Public EC2 → 🔐 VPN Tunnel → Private EC2 (Database)

🔐 Key Highlights:
✔ Configured IPSec (IKEv1) manually using strongSwan
✔ Enabled EC2 as VPN router (IP forwarding + src/dst check disabled)
✔ Implemented secure DB access without public exposure
✔ Configured route tables, NAT Gateway & security groups
✔ Established both Tunnel1 & Tunnel2 for failover

🧪 Final Result:
Successfully connected to a private MySQL database over VPN from another network — no public access required.

🧠 What I learned:

* Deep understanding of AWS VPC networking
* Real-world VPN architecture & troubleshooting
* Security-first infrastructure design
* High availability networking concepts

This project gave me practical exposure to real production-like cloud networking setups.

#AWS #CloudComputing #DevOps #Networking #CyberSecurity #VPN #Linux #MySQL #CloudProjects #OpenToWork
