## Requirements

In order to reboot machines they must be running the yadt-minion. As a consequence, it is not possible to automatically reboot RHEL 5 machines.

A modularized configuration is not required to reboot machines, however it is required:

 * if you'd like to configure which artefacts lead to a reboot
 * if you'd like to configure how long YADT should wait for a machine to come back up


## Reboot situation

A machine is eligible for a reboot when either of those conditions are true:

* There is a pending update, which has been configured to reboot the machine when it occurs (see below)
* The machine is running an outdated kernel (ex. `uname -r` yields kernel-6 but kernel-8 is installed).
 

The machine will be rebooted during the update phase when all services are down.


__Consequences__:


 * Updating and rebooting is done with the `update` command. **It is done by default so no special syntax is necessary. Rebooting can be disabled by using the `no-reboot` option.**
 * A machine with no pending updates will be rebooted nonetheless if it runs an outdated kernel
 * Since it is essentially an augmented update, passing host URIs will result in only those hosts being eligible for a reboot (e.G. `update host://foobar` can _only_ reboot `foobar`)
 

## Configuration

### Configuring an artefact to reboot after an update
	
This is a client-side setting and thus requires modularized configuration.
The following configuration snippet needs to be delivered to /etc/yadt.conf.d/ :

`/etc/yadt.conf.d/reboot-example.yaml`
```yaml
 {
    'settings':{
        'ARTEFACTS_INDUCING_REBOOT': ['my-package-that-needs-rebooting']
    }
}
```
Where 

`my-package-that-needs-rebooting` is obviously the name of the package that should lead to a reboot when it is updated.

### Configuring the SSH poll timeout
	
This is a client-side setting and thus requires modularized configuration
The amount of time that YADT is willing to wait for a machine to reboot is configured on a per-client basis.

The following configuration snippet needs to be delivered to `/etc/yadt.conf.d/` :

 

`/etc/yadt.conf.d/reboot-timeout.yaml`
```yaml
{
    'settings':{
        'ssh_poll_max_seconds': 120
    }
}
```
The default (when no timeout is configured, e.G. yadt.services not modularized) is to wait 120 seconds (2 minutes).