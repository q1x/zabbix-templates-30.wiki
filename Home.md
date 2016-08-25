# Introduction
**Zabbix-templates-30** uses the a role based design pattern for it's [Zabbix](http://www.zabbix.com) template design.
This wiki is used to document the underlying ideas and conventions used in the design pattern.

The idea for the pattern is loosely based on the 'Roles and Profiles' pattern used in the Puppet community.
See [this presentation](https://puppet.com/presentations/designing-puppet-rolesprofiles-pattern) on the concept by [Craig Dunn](https://github.com/crayfishx) or his [blogpost](http://www.craigdunn.org/2012/05/239/) about it.

The basic idea is that each component (server, network device, etc.) in your IT infrastructure has to fulfill a certain role in said infrastructure. This role is defined by a set of duties that the devices handles.
For instance, a typical webserver would have the following underlying duties to be able to fulfill it's role:

- Network connectivity (availability checks)
- Resources to handle requests (CPU, Memory, Filesystems, bandwidth)
- A functioning OS (Linux)
- A working webserver application (Apache)

To understand how the different layers of templates are organised, see the [[Template Hierarchy|Template Hierarchy]] page.
