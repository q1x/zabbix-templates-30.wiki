The template hierarchy uses inherentence via template linking to model a monitoring profile which can be linked to a host.
The advantage of using template linking in multiple layers is that you can override usermacros on any of the levels to achieve a different behaviour for items or triggers that reside on a lower level in the chain.

# Task Templates

Task templates are the lowest layer of templates used in the template hierarchy. They contain items, triggers and graphs to only monitor a specific function of a host. For instance, the template `t_task_icmp_ping` only monitors host reachability via ICMP.

The usermacros used in the task templates provide sane defaults for item parameters and triggers to function. If needed, they can be overruled from higher level templates by overriding the [user macros](https://www.zabbix.com/documentation/3.0/manual/config/macros/usermacros).

It is allowed to create triggers on these templates, however, as they only give a very narrow insight into only a narrow part of the overal host state, it is recommended to only configure triggers with a severity level up to the Average severity level.

Graphs can be created that use the items from the template. Host screens are generally not useful on this level.

Preferably, [LLD](https://www.zabbix.com/documentation/3.0/manual/discovery/low_level_discovery) should be used to populate items, graphs and triggers.

# Duty Templates

Duty templates are used to combine data from lower task templates into a view of a particular service or duty of a host.
The duty level templates should not contain any items, except for [calculated items](https://www.zabbix.com/documentation/3.0/manual/config/items/itemtypes/calculated) that calculate a service state or item averages based on item values from task level items.

Triggers on this level in the template hierarchy will represent the state of a certain duty that the host has and therefor can be up to 'High' in severity level.

Graphs can combine items from multiple module level templates if so desired.
Also, it makes sense to create host screens on this level to give a broader overview of a hosts functioning although the Role templates might be better suited for this.

# Role Templates

Role templates merge the various duties into a hosts role, for instance `LAMP server` or `Brand-X Access Switch`.

If needed, [calculated items](https://www.zabbix.com/documentation/3.0/manual/config/items/itemtypes/calculated) and triggers can be used to provide host level information. Triggers can go up to the disaster severity level.

The role level templates are perfect to configure a host level dashboard in the form of a host screen.

# Profile Templates

The **sole** purpose of the profile template is to add a layer in the hierarchy where we can override lower level usermacros to set macros for a host role within a certain environment.
Profile templates *don't* contain any graphs, screens, items or triggers, all of those are inherited from lower level templates.

A profile template should be the only (exclusive) template that is linked to an actual host in Zabbix.
In some cases this can mean that the profile template is just an empty shell, containing no customisations.
We still do this as we want to be able to tweak the used template to our environment even if the underlying templates are updated with other defaults for the used usermacros. This way we can retain our current behaviour.
