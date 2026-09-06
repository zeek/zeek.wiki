Since version 9.0, Zeek ships with a zeek-systemd-generator.

Checkout the online documentation: https://docs.zeek.org/en/master/advanced/deployment/systemd.html

---

When using Zeek's [supervisor framework](https://docs.zeek.org/en/master/frameworks/supervisor.html),
Zeek acts as a basic service manager. This puts it in conflict with other
service managers on the system. On Linux systems, the most common of these today
is [systemd](https://www.freedesktop.org/wiki/Software/systemd/). This page
collects ideas for aligning/integrating the supervisor with systemd, which'll
pay off in the forthcoming, supervisor-driven cluster management framework.

This page is not about running current Zeek clusters under systemd. This is
relatively straightforward to do, e.g. by defining each node in the cluster as a
separate service, and tying them together via a target unit.

We will never _require_ systemd for running Zeek. Not only do people run Zeek in
production on platforms other than Linux, at also aligns poorly with more
lightweight container-driven deployments.

## Scope units

Scopes are a type of systemd unit that entities other than systemd can manage
programmatically. They represent sets of processes, and enable a subset of the
control features that systemd provides for service units. Since processes
created by Zeek's supervisor aren't managed by systemd, scopes provide a good
compromise. Under the hood, systemd creates a cgroup for the scope and puts the
requested processes into it.

The main features enabled by scopes include [resource
control](https://www.freedesktop.org/software/systemd/man/systemd.resource-control.html)
for CPU, memory, and I/O, and the introduction of a process inspection granularity that
naturally fits Zeek (e.g, show resource usage of all worker nodes).

### Example

Here's an example of what this looks like in a cluster with two worker processes. Given this cluster ...

```
zeek(1751562)---zeek.stem(1751563)-+-zeek.controller(1751574)
                                   |-zeek.instance-1(1751573)
                                   |-zeek.logger-01(1752216)
                                   |-zeek.manager(1752219)
                                   |-zeek.worker-01(1752217)
                                   `-zeek.worker-02(1752218)
```

... a scope for the workers looks like this:

```
$ systemctl status zeek-cluster-worker.scope
● zeek-cluster-worker.scope
     Loaded: loaded (/run/systemd/transient/zeek-cluster-worker.scope; transient)
  Transient: yes
     Active: active (running) since Mon 2021-11-08 13:14:18 PST; 1min 15s ago
      Tasks: 20 (limit: 38341)
     Memory: 16.0K
     CGroup: /system.slice/zeek-cluster-worker.scope
             ├─1752217 zeek -C -j test-a2c.zeek
             └─1752218 zeek -C -j test-a2c.zeek

Nov 08 13:14:18 swinetrek systemd[1]: Started zeek-cluster-worker.scope.
```

Once established, unit files with `[Scope]` sections can now apply constraints
to the process set. Systemd's [drop-in mechanism](https://steveazz.xyz/micro/systemd-drop-in/) applies to these files.

For tinkering, you can currently do this manually via
[busctl](https://unix.stackexchange.com/questions/525740/how-do-i-create-a-systemd-scope-for-an-already-existing-process-from-the-command).
If not already defined, you may need to set environment variables as follows to use busctl.

```
$ export DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$UID/bus
$ export XDG_RUNTIME_DIR=/run/user/$UID
```

### Implementation sketch

To establish or update scopes, calls into libsystemd (see below) need to provide
the set of processes to have in the scope. If we add plugin hooks for the
Supervisor's main process management operations, we'd define natural points for
doing so and can keep systemd functionality out of Zeek itself. A plugin could
then hook in and do the libsystemd calls.

## Logging

Scopes also naturally group the stdout/stderr logs of the processes in the
scope. We could make the logs more granular for journalctl use by logging
explicitly via libsystemd. For details, see
[here](http://0pointer.de/blog/projects/journal-submit.html). This could apply
to a subset of Zeek logs (reporter logs, say), again via a plugin.

## libsystemd

Systemd provides a library that third parties can use to communicate with
systemd. Under the hood, this uses d-bus, which brings up questions regarding
synchronous vs asynchronous I/O. For simple use cases in the supervisor
synchronous communication seems fine, for more complex settings we could use an
I/O source in Zeek.

## References

- [Systemd units](https://www.freedesktop.org/software/systemd/man/systemd.unit.html)

- [Systemd scopes](https://www.freedesktop.org/software/systemd/man/systemd.scope.html)

- [Systemd resource control](https://www.freedesktop.org/software/systemd/man/systemd.resource-control.html)

- [Managing scopes via the command line](https://unix.stackexchange.com/questions/525740/how-do-i-create-a-systemd-scope-for-an-already-existing-process-from-the-command)
