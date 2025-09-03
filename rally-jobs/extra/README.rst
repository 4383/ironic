Extra files
===========

All files from this directory will be copy pasted to gates, so you are able to
use absolute path in rally tasks. Files will be in ~/.rally/extra/*

Use Cases
---------

This directory can contain:

* Configuration files needed by scenarios
* Test data files (e.g., driver configuration templates)
* Hardware profiles for testing
* Custom deployment scripts
* Any other files that scenarios need to reference with absolute paths

For Ironic specifically, you might include:

* Hardware driver configuration templates
* Sample node definitions
* Network configuration files
* Boot image specifications