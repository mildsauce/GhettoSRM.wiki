I just spent a few hours generalizing this from what I originally wrote for work. At its current stage, it is not well tested and should only be used in test environments or to see how failing over would work. 

It does a few cool things:
* Configures IP address on the Windows virtual machines at startup
* Checks what VMs are not configured for vSphere replication at the production site
* Has a function to install the "Glue Script" inside the VM

The glue script has only been tested on Windows Server 2008R2+ with PowerShell 5 and WMF 5.1, but you could write glue scripts in bash for Linux guest operating systems.

