Items can be used to dynamically fill inventory fields in Zabbix.
However, only one item can fill an inventory field at a time.
To prevent a clash between items we need to keep track of the used inventory fields and their respective item keys.

|API Name               |Description                 |Item Key(s)     |
|-----------------------|----------------------------|----------------|
|alias                  |Alias.                      |t_task_apps_zabbix_agent_active:agent.hostnama |
|asset_tag              |Asset tag.                  |                |
|chassis                |Chassis.                    |                |
|contact                |Contact person.             |                |
|contract_number        |Contract number.            |                |
|date_hw_decomm         |HW decommissioning date.    |                |
|date_hw_expiry         |HW maintenance expiry date. |                |
|date_hw_install        |HW installation date.       |                |
|date_hw_purchase       |HW purchase date.           |                |
|deployment_status      |Deployment status.          |                |
|hardware               |Hardware.                   |                |
|hardware_full          |Detailed hardware.          |                |
|host_netmask           |Host subnet mask.           |                |
|host_networks          |Host networks.              |                |
|host_router            |Host router.                |                |
|hw_arch                |HW architecture.            |                |
|installer_name         |Installer name.             |                |
|location               |Location.                   |                |
|location_lat           |Location latitude.          |                |
|location_lon           |Location longitude.         |                |
|macaddress_a           |MAC address A.              |                |
|macaddress_b           |MAC address B.              |                |
|model                  |Model.                      |                |
|name                   |Name.                       |system.hostname |
|notes                  |Notes.                      |                | 
|oob_ip                 |OOB IP address.             |                |
|oob_netmask            |OOB host subnet mask.       |                |
|oob_router             |OOB router.                 |                |
|os                     |OS name.                    |                |
|os_full                |Detailed OS name.           |                |
|os_short               |Short OS name.              |                |
|poc_1_cell             |Primary POC mobile number.  |                |
|poc_1_email            |Primary email.              |                |
|poc_1_name             |Primary POC name.           |                |
|poc_1_notes            |Primary POC notes.          |                |
|poc_1_phone_a          |Primary POC phone A.        |                |
|poc_1_phone_b          |Primary POC phone B.        |                |
|poc_1_screen           |Primary POC screen name.    |                |
|poc_2_cell             |Secondary POC mobile number.|                |
|poc_2_email            |Secondary POC email.        |                |
|poc_2_name             |Secondary POC name.         |                |
|poc_2_notes            |Secondary POC notes.        |                |
|poc_2_phone_a          |Secondary POC phone A.      |                |
|poc_2_phone_b          |Secondary POC phone B.      |                |
|poc_2_screen           |Secondary POC screen name.  |                |
|serialno_a             |Serial number A.            |                |
|serialno_b             |Serial number B.            |                |
|site_address_a         |Site address A.             |                |
|site_address_b         |Site address B.             |                |
|site_address_c         |Site address C.             |                |
|site_city              |Site city.                  |                |
|site_country           |Site country.               |                |
|site_notes             |Site notes.                 |                |
|site_rack              |Site rack location.         |                |
|site_state             |Site state.                 |                |
|site_zip               |Site ZIP/postal code.       |                |
|software               |Software.                   |                |
|software_app_a         |Software application A.     |t_task_apps_zabbix_agent_active:agent.version   |
|software_app_b         |Software application B.     |                |
|software_app_c         |Software application C.     |                |
|software_app_d         |Software application D.     |                |
|software_app_e         |Software application E.     |                |
|software_full          |Software details.           |                |
|tag                    |Tag.                        |                |
|type                   |Type.                       |                |
|type_full              |Type details.               |                |
|url_a                  |URL A.                      |                |
|url_b                  |URL B.                      |                |
|url_c                  |URL C.                      |                |
