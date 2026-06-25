# Site-to-Site-IPSec-VPN-Implementation
🔐 Site-to-Site IPSec VPN | Cisco Packet Tracer Lab

What I Implemented & Learned:
🔒 IPSec VPN Configured a fully functional site-to-site IPSec tunnel between SITE1-R and SITE2-R, securing all inter-site communication over the public network.

🔑 IKE Phase 1 (ISAKMP) Established a secure management channel using HAGLE parameters including Hash, Authentication, Group, Lifetime and Encryption to negotiate the initial security association.

🔑 IKE Phase 2 (IPSec Transform Set): Defined the crypto map and transform set responsible for encrypting and authenticating the actual data traffic flowing between both sites.

🌐 How IPSec VPN Works Gained a deep understanding of how IPSec encapsulates, authenticates and encrypts packets as they traverse untrusted public networks.

📋 Extended Numbered ACL: Created extended numbered Access Control Lists to precisely match and define interesting traffic between the source subnet 192.168.10.0/24 and destination subnet 192.168.20.0/24, ensuring only the intended traffic is selected for VPN encryption.

🗺️ Static Default Routes: Configured default static routes on both SITE1-R and SITE2-R pointing toward the Internet router to ensure proper WAN reachability.

🔀 ISP Transit Routes: Added static routes on the Internet router to maintain reachability to both LAN subnets across the topology.

🖥️ Static IP Addressing: Manually assigned static IP addresses to all end devices including PC1, PC2, PC3 and PC4 across both branch sites.
