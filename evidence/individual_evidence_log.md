# CCSE-102 - Individual Laboratory Evidence Log
Student Name: Desmond Buh Kuum 
registration number: C11/26/CCSE/17860 
Linux distribution and version: Kali GNU/Linux Rolling and the version is 2024.3
Date:Wednesday,2 December 2026



## Lab 1 - Governance and access

Commands executed:  
python3 azlocal.py init
python3 azlocal.py group create rg-icdfa-lab --owner Student --environment training
python3 azlocal.py group list
python3 azlocal.py access assign analyst Reader group:rg-icdfa-lab
python3 azlocal.py access check analyst write group:rg-icdfa-lab
python3 azlocal.py --actor analyst vm create denied-demo --group rg-icdfa-lab

python3 azlocal.py group lock rg-icdfa-lab
python3 azlocal.py policy
python3 azlocal.py group unlock rg-icdfa-lab
python3 azlocal.py monitor logs --limit 12

Observed output: 
The local simulator was used to examine resource governance and access management. The role assignment test demonstrated how permissions are assigned to users according to their responsibilities. The resource group policy checks were used to identify governance and configuration issues.

RBAC denial test result:
The RBAC denial test demonstrated that a user assigned a read-only role could view permitted resources but could not perform an unauthorized write operation. The attempted write operation was denied by the simulator, demonstrating the principle of least privilege.

Resource group policy findings: 
The resource group policy checks were used to identify policy compliance issues and configuration weaknesses. 

Screenshots / output file references:

- `c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB1_01_Resource_Group_Creation.png.JPG`
- `c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB1_02_RBAC_Role_Assignment.png`
- `c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB1_04_Denied_Write_Operation 1.png`
- `c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB1_04_Denied_Write_Operation 2.JPG`
- `c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB1_05_Policy_Compliance_Findings.png04_rbac_denied_write.png`



---

## Lab 2 - Compute, virtual network and real Linux service

Simulated VM lifecycle proof:  
The local simulator was used to demonstrate virtual machine lifecycle operations, including checking the VM state and performing the required start or stop operations. The simulator provided evidence of the VM state transitions.

NSG rule and packet decision proof: 
Network Security Group (NSG) rules were examined to understand how network traffic is allowed or denied. The SSH rule was identified as insecure when access was permitted from `0.0.0.0/0`. The rule was subsequently reviewed and remediated by restricting access. Packet decision tests were used to demonstrate the effect of the network rules.

Real Linux service health-check output:  
A real Linux service was checked locally on Kali Linux. The service health check was used to establish whether the service was running and responding as expected.

Service checked: health_service.py
Command used: curl http://127.0.0.1:8088/health

- `c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB2_07_Linux_Service_Status.png`


SSH connection or local-only alternative:  
SSH access was tested using the available local environment and simulator. Where a remote SSH connection was not available, the local-only simulator alternative was used to demonstrate the network access decision.

Security observations:  
Allowing SSH access from all IP addresses creates unnecessary exposure to unauthorized connection attempts. SSH access should be restricted to trusted IP addresses and protected with strong authentication. Network rules should be reviewed regularly.

Screenshots / output file references:
- `c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB2_06_SSH_Security_Finding.png`
- `c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB2_08_Network_Security_Remediation.png`

- Added VM lifecycle and Linux service health-check screenshots and others.
- `c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB2_01_Virtual_Machine_Creation.JPG`
- `c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB2_02_VM_Lifecycle_Management.png`
- `c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB2_03_Network_Security_Group_Rules.png`
- `c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB2_04_Allowed_Network_Connection.png`
- `c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB2_05_Denied_Network_Connection.png`
- `c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB2_07_Linux_Service_Status.png`


---

## Lab 3 - Storage, integrity and recovery

Uploaded file SHA-256:  
c067bc4c4808c9543f5c295cd5b41364b2705f7e2c6039394230589a1cf934f3

Verification before restore:  
The uploaded file's SHA-256 checksum was calculated and recorded. The checksum was used to verify file integrity by comparing the calculated hash with the recorded reference hash.

Backup label:known-good


State change before restore:  
The virtual machine was stopped before the restore operation to demonstrate a recovery scenario.

Restore outcome:  
The simulator's restore operation was performed using the previously created backup. The restored resource state was checked to confirm the recovery operation completed as expected.

Scope / recovery limitations:
The local simulator demonstrates backup and restore operations using its supported resource data. Its backup mechanism restores simulator inventory or configuration data; it should not be treated as a complete backup of real virtual machine disks, application data, or all storage objects. A production recovery solution would require comprehensive backups and tested recovery procedures.

Screenshots / output file references:
- `c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB3_02_File_Upload.png`
- `c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB3_04_Data_Integrity_Verification.pngg`
- `c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB3_01_Storage_Configuration.pngg`
- `c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB3_06_Resource_State_Change.png`
- `c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB3_07_Backup_Restore.png`

---

## Lab 4 - Monitoring and incident operations

Alert threshold and evaluated alerts:  
Monitoring and alert evaluation were performed using the local simulator. The configured threshold was used to evaluate the available monitoring data and identify whether an alert condition had been reached.


Metric monitored: high-cpu (or CPU utilization on vm-demo)
Configured threshold: 85 (or 85%)
Outpu:
`c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB4_03_Alert_Evaluation.png`


Audit trail finding:  
The audit trail was examined to identify recorded operations and access-related events. The records demonstrated the importance of maintaining an audit history for accountability, monitoring, and incident investigation.
Audit Trail output screenshots
`c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB4_04_Audit_Trai 1.JPG`
`c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB4_04_Audit_Trai 2.JPG`
`c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB4_04_Audit_Trai 3.JPG`
`c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB4_04_Audit_Trai 4.JPG`
`c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB4_04_Audit_Trai 5.JPG`




Risk register and remediation: 
A risk register was prepared to document identified security weaknesses, their likelihood and impact, risk scores, proposed controls, responsible owners, evidence references, and residual risks.

The main risks identified included:
- Excessive user permissions or unauthorized write access.
- Unrestricted SSH access from any IP address.
- Insecure cloud storage configuration.
- Failure to verify file integrity.
- Incomplete backup and recovery coverage.

Recommended remediations included applying least-privilege access, restricting SSH access to trusted sources, enforcing secure storage settings, verifying file integrity with SHA-256, and testing backup and recovery procedures.

Final integrity-checked report:  
The final laboratory report was prepared using the collected evidence, screenshots, command outputs, security observations, and completed risk register. The report was checked for completeness and file integrity using a SHA-256 checksum.

 the final report filename and its SHA-256 hash
c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB4_04_Audit_Trai 5.JPG`
`c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB4_07_Final_Report.png`
`c:\Users\Santos\Desktop\ICDFA\CERTIFIED  Cloud Security Engineering\AZURE\CCSE-102 — Azure Operations & Administration\Screenshots\LAB4_07_Final_Report_Integrity.png`


---

## Academic integrity

I performed the laboratory exercises using local resources and the provided Linux/Python simulator. I did not use real Microsoft Azure resources.

What AI assistance (if any) I used:  
I used ChatGPT for assistance in understanding the laboratory instructions, explaining technical concepts such as RBAC, NSG rules, SHA-256 integrity verification, backup and recovery, and monitoring. I also used AI assistance to help organize the risk register and structure this evidence log. The laboratory activities and evidence submitted are based on the work I performed using the local simulator and Kali Linux environment. I reviewed the content and am responsible for ensuring that the submitted screenshots, command outputs, and results accurately represent my own work.