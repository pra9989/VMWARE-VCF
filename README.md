# VMWARE-VCF
VMware Cloud Foundation
<img width="1009" height="836" alt="image" src="https://github.com/user-attachments/assets/cbc8b540-5a57-42f5-8a80-2d862368b8ff" />
Core Components (The Integrated Stack)
VCF integrates and automates the core components of the VMware ecosystem into a tested, validated, and consistently managed stack:

Compute: VMware vSphere (including ESXi and vCenter Server) for virtualization.
Storage: VMware vSAN for software-defined, hyper-converged storage, pooling local disks into a shared datastore.
Networking & Security: VMware NSX for network virtualization, providing logical switching, routing, and crucial security features like micro-segmentation.
Automation & Management: SDDC Manager acts as the central control plane, automating the entire lifecycle of the VCF environment, from initial deployment to patching and upgrades.
VCF defines two primary types of Workload Domains: the Management Domain and Workload Domains (often called Virtual Infrastructure or VI Workload Domains).

🏗️ Management Domain
The Management Domain is the foundation and control plane of your entire VCF environment. It is the first domain deployed during the VCF “bring-up” process and is designed to host all the critical management and operational components.

Key Characteristics:
Core Function: Hosts the infrastructure components responsible for deploying, managing, and maintaining the VCF stack.
Components Hosted:
