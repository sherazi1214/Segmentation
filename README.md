# Segmentation

## Segmentation
**English:**
Segmentation means dividing a network, system, or environment into smaller, isolated parts (segments) to control traffic flow and limit the spread of attacks. Each segment can have its own security policies.

**Urdu:**
Segmentation ka matlab hai network ya system ko chhote isolated parts me divide karna, taake traffic control ho aur agar ek segment compromise ho jaye to doosra safe rahe. Har segment ke apne security rules ho sakte hain.

###Example:

Corporate network segmented into HR, Finance, and IT zones.

Attack in HR zone can’t directly affect Finance zone.

## Security Zone
**English:**
A security zone is a logical or physical part of a network with a specific security level and set of rules. Zones help organize and enforce policies based on trust levels.
**Urdu:**
Security zone ek logical ya physical area hota hai jisme specific security level aur rules apply hote hain. Isse hum trust level ke hisaab se policies set kar sakte hain.

## Common Zones:

Trusted Zone → Internal network (high trust)

DMZ (Demilitarized Zone) → Public-facing services like web servers (medium trust)

Untrusted Zone → Internet (no trust)

## Micro-Segmentation
**English:**
Micro-segmentation is a more granular form of segmentation, often at the application or workload level. It applies strict security policies to each workload, even within the same network segment, using software-defined networking (SDN) or virtualization.

**Urdu:**
Micro-segmentation segmentation ka advanced form hai, jahan hum har application, workload, ya VM ke liye alag policies banate hain, chahe woh ek hi network me ho. Isme SDN ya virtualization ka use hota hai.

Benefit: Stops lateral movement — even if attacker enters, they can’t move freely to other workloads.

## Isolation
**English:**
Isolation means separating systems, processes, or applications so that they cannot directly interact unless explicitly allowed. This reduces the attack surface.
 **Urdu:**
Isolation ka matlab hai systems, processes ya applications ko alag kar dena taake woh ek doosre ke saath direct interact na karein jab tak explicitly allow na ho.

### Examples:

Malware analysis in a sandbox environment.

Guest Wi-Fi isolated from corporate LAN.

### Virtualization
**English:**
Virtualization is the creation of virtual versions of resources like servers, networks, storage, or desktops. It allows multiple virtual machines (VMs) to run on a single physical host, each isolated from others.

**Urdu:**
Virtualization ka matlab hai physical resource ka virtual version banana, jaise ke virtual server, network ya storage. Ek physical machine par multiple VMs run ho sakte hain jo ek doosre se isolated hote hain.

## Types of Virtualization:

Server Virtualization → Multiple virtual servers on one physical server.

Network Virtualization → Virtual networks over physical infrastructure.

Desktop Virtualization → Virtual desktops accessed remotely.

Storage Virtualization → Pooling multiple storage devices as one.

## In short:

Segmentation → Break network into parts.

Security Zone → Area with specific trust level & policies.

Micro-Segmentation → Granular, per-app/workload isolation.

Isolation → Prevent interaction unless explicitly allowed.

Virtualization → Virtual versions of physical resources with isolation.
