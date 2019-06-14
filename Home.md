I just spent a few hours generalizing this from what I originally wrote for work. At its current stage, it is not well tested and should only be used in test environments or to see how failing over would work. 

It does a few cool things:
* Configures IP address on the Windows virtual machines at startup
* (soon) Checks what VMs are not configured for vSphere replication at the production site

