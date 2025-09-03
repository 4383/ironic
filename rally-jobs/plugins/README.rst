Rally Plugins
=============

This directory contains custom Rally plugins specific to Ironic.

Plugin Development
------------------

Rally plugins allow you to extend Rally's functionality. For Ironic, you might
want to create custom scenarios that test specific bare metal provisioning
workflows.

Example plugin structure::

    from rally_openstack import consts
    from rally_openstack.task.scenarios.ironic import utils
    from rally.task import scenario

    @scenario.configure(name="IronicNodes.custom_scenario", 
                       platform="openstack")
    class CustomNodeScenario(utils.IronicScenarioMixin, scenario.Scenario):
        """Custom scenario for Ironic node operations."""
        
        def run(self, **kwargs):
            """Run the custom scenario."""
            # Custom implementation here
            pass

Useful Plugin Types
-------------------

* **Scenario plugins**: Define new benchmark scenarios
* **Context plugins**: Set up test environments (e.g., pre-create nodes)
* **SLA plugins**: Define custom success criteria
* **Cleanup plugins**: Handle resource cleanup after tests

For more information on plugin development, see:
https://rally.readthedocs.io/en/latest/plugins/index.html