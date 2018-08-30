#Bootstrap Juju Controller

The juju controller can only be added once it has been commissioned by MAAS.

1. Add a maas cloud for juju:
- juju add-cloud mymaas (select maas and enter the maas API url)
- juju add-credential mymaas (admin and maas.admin.key)

2. Bootstrap the juju controller:
- juju bootstrap --debug --no-gui --bootstrap-constraints tags=juju mymaas myjujucontroller
