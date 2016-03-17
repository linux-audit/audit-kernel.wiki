# Feature Description

The problem is that devices can be added or removed from a system and the audit subsystem may have no context or ability to know which device and its details for further auditing tasks.

# Feature Design

The kernel recognises devices being added and removed via the device_add ( drivers/base/core.c ) function which delegates work to the relevant driver through a notifier callback chain.  

    device_add()
       if (dev->bus)
                blocking_notifier_call_chain(&dev->bus->p->bus_notifier,
                                             BUS_NOTIFY_ADD_DEVICE, dev);
    device_del()
        if (dev->bus)
                blocking_notifier_call_chain(&dev->bus->p->bus_notifier,
                                             BUS_NOTIFY_DEL_DEVICE, dev);

Hooking into this notifier chain and introspecting the dev nodes and push the data into the audit subsystem.  Some subsystems have existing blocking notifier call chains, these may need to be used instead.

# Development Tasks

1) Build out of tree kernel module for testing.
   * This was not possible due to some symbols not being exported for out of tree ( audit_log_untrustedstring )
   * This needs to be done -in- tree either as its own file or part of each subsystem.

2) Build this as part of the existing systems that use their own registrations systems.


# Functional Testing and Verification

USB Devices being plugged in generate an audit device with strings escaped.

#### Example Audit Records

##### Decoded:

    $ ausearch -ts today |grep AUDIT_DEVICE
    audit: type=AUDIT_DEVICE audit(1457334130.743:6): op="add" bus="usb" manufacturer="QEMU", product="QEMU USB     STORAGE" devmajor="3" devminor="4" serial="4311031A"

##### Encoded:

# Bugzilla and Issue Trackers

[GH/audit-kernel #1](https://github.com/linux-audit/audit-kernel/issues/1)

[RHBZ #1210949](https://bugzilla.redhat.com/show_bug.cgi?id=1210949)
