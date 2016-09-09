# Templates

## Visible name
Templates have 2 name fields in Zabbix, the 'Template name' and the 'Visible name'.
We use the 'Visible name' to represent the template in human readable form as it is the name a Zabbix operator will normally see when using the GUI.
The name always starts with the string 'Template' followed by the template type (Task, Duty, Role or Profile), the template category and the template name.
A double colon is uses as a field seperator. Use underscores instead of spaces in the template name.

e.g.: `Template::Duty::OS::Windows`

## Template name
The more technical 'Template name' is the name that we will mostly use in scripts and within Zabbix configuration.
As such, we will define stricter rules in using this naming field.
Spaces will not be allowed, as this could break some poorly written scripts and makes parsing of the names more difficult.
An underscore is used as a word separator within the name. Template names will be written in lowercase.

Names consist of a number of fields and will always start with the first field containing the prefix `t_` to indicate the fact that we are dealing with a template. 
The second field contains a denominator for the template type (see [[Hierarchy|Template Hierarchy]]):

- Tasks: `task`
- Duties: `duty`
- Roles: `role`
- Profiles: `prof`


# Hostgroups
Hostgroups are used to group templates per template type (see [[Hierarchy|Template Hierarchy]]) and per category.

As hostgroups lack hierarchy in Zabbix 3.0.x (see [ZBXNEXT-1262](https://support.zabbix.com/browse/ZBXNEXT-1262)), we need to define another way to organise the templates in a hierarchical way.
We will define hierarchy via fields in the hostgroup name.
To allow easier navigation, a double colon (::) is used to separate the various fields within the group name.
This will also make it easier to parse the group names in API scripts until [ZBXNEXT-2934](https://support.zabbix.com/browse/ZBXNEXT-2934) is implemented.

Template hostgroups start with the prefix `Templates`, followed by the template classification (tasks, duties, etc.) and a template category. The category can have multiple levels, for example: `Templates:Tasks::Apps::Mon`.

# Usermacros
By Zabbix specifications, user macros are always written in upper case and cannot contain spaces (see [documentation](https://www.zabbix.com/documentation/3.0/manual/config/macros/usermacros)).
Therefor, we will use the underscore as a word separator within the macro name.

The macro name consists of several fields. The first field specifies the primary function for the macro. This will allow us to quickly see where a macro is used.

- `I_`:	Items (parameters)
- `T_`:	Triggers (function parameters and expressions)
- `L_`: LLD filter macro (regex)

