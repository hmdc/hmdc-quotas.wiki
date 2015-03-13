# HMDCQuotas functions

    from hmdcquotas import HMDCQuotas
    quotas = HMDCQuotas()

    # Convert quota unit to KB
    quotas.convert_to_kb(disk_limit)
    # e.g. quotas.convert_to_kb("50G")

    # Modify a quota
    quotas.modify(action, group, volume, vserver, disk_limit, file_limit)
    # available actions = {add, delete, modify, search}
    # group = group name
    # volume = NetApp volume name
    # vserver = NetApp vserver name
    # disk_limit = disk space quota (e.g. "50G"), optional
    # file_limit = int value, optional
