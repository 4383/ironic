Rally job related files
=======================

This directory contains rally tasks and plugins that are run by OpenStack CI.

Structure
---------

* plugins - directory where you can add rally plugins. Almost everything in
  Rally is a plugin. Benchmark context, Benchmark scenario, SLA checks, Generic
  cleanup resources, ....

* extra - all files from this directory will be copy pasted to gates, so you
  are able to use absolute paths in rally tasks.
  Files will be located in ~/.rally/extra/*

* task-ironic.yaml is a task that is run in gates against OpenStack with
  Ironic Bare Metal Service deployed by DevStack

Ironic Scenarios
----------------

The Rally scenarios included test core Ironic operations:

* **Node Operations**: Node lifecycle management (create, list, delete)
* **Chassis Operations**: Chassis management for organizing bare metal hardware
* **Port Operations**: Network port management for bare metal nodes

These scenarios focus on the fundamental CRUD operations that are most
commonly used in Ironic deployments and provide good coverage of the
service's performance characteristics.

Useful links
------------

* More about Rally: https://rally.readthedocs.io/en/latest/
* Rally release notes: https://rally.readthedocs.io/en/latest/project_info/release_notes/archive.html
* How to add rally-gates: http://rally.readthedocs.io/en/latest/quick_start/gates.html
* About plugins: https://rally.readthedocs.io/en/latest/plugins/index.html
* Rally samples: https://github.com/openstack/rally/tree/master/samples/
* Ironic documentation: https://docs.openstack.org/ironic/latest/