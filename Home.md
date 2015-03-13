# HMDCQuotas functions

    from hmdcquotas import HMDCQuotas
    quotas = HMDCQuotas()

**Convert quota unit to KB**

Example: `quotas.convert_to_kb("50G")`

**Find a vserver by volume**

Example: `get_vserver("projects_ci3")`

**Modify quotas directly**

Example: `quotas.modify("add", "admin", "projects", "nc-hmdc-svm01-mgmt", "50G", 655362)`

Note: disk_limit and file_limit are optional