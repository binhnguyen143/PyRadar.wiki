<!-- Source: https://github.com/binhnguyen143/qradar_api_26.0_docs/blob/master/c_rest_api_version260_system_intro.html -->

<article role="article" aria-labelledby="c_rest_api_version260_system_intro__title__1">
<h1 class="topictitle1" id="c_rest_api_version260_system_intro__title__1">system endpoints</h1>


<div class="body conbody"><p class="shortdesc">Use the references for REST API 26.0 system endpoints.</p>
<p></p>
</div>

<aside role="complementary" aria-labelledby="c_rest_api_version260_system_intro__title__1"><nav role="navigation">
<ul class="ullinks">
<li class="ulchildlink"><strong><a href="26.0--system-about-GET">GET /system/about</a></strong><br>
Retrieves the current system information</li>
<li class="ulchildlink"><strong><a href="26.0--system-authorization-password_policies-GET">GET /system/authorization/password_policies</a></strong><br>
Retrieves a list of Password Policies that exist on the system</li>
<li class="ulchildlink"><strong><a href="26.0--system-authorization-password_policies-id-GET">GET /system/authorization/password_policies/{id}</a></strong><br>
Retrieves a single Password Policies that exist on the system</li>
<li class="ulchildlink"><strong><a href="26.0--system-authorization-password_policies-id-POST">POST /system/authorization/password_policies/{id}</a></strong><br>
  Update a single Password Policies available on the system. This policy  defines the requirements for passwords that are stored locally, and that  will be enforced on login or while creating a new user, or while a user  is updating their password.  </li>
<li class="ulchildlink"><strong><a href="26.0--system-authorization-password_validators-POST">POST /system/authorization/password_validators</a></strong><br>
Creates a new password validator for the provided password based           on the current Password Policy.</li>
<li class="ulchildlink"><strong><a href="26.0--system-authorization-settings-GET">GET /system/authorization/settings</a></strong><br>
Gets the Authentication Settings for the system. These settings apply to all methods of authentication with the following exceptions.   </li>
<li class="ulchildlink"><strong><a href="26.0--system-authorization-settings-POST">POST /system/authorization/settings</a></strong><br>
Updates the Authentication Settings. Changes to these values take effect immediately, but are not retroactive. For example, a change to the inactivity_timeout setting will not change the inactivity timeout for currently logged in users.   When setting the account_lockout and host_lockout fields simultaneously, consider how they will operate. e.g. if the account based lockout configuration is less restrictive than the host based lockout configuration, a single host will be able to attempt to log in with multiple accounts before the IP address of the caller is locked out. Also, if users of the system are behind a proxy, consider disabling the host based lockout and enabling the account based lockout.</li>
<li class="ulchildlink"><strong><a href="26.0--system-email_servers-GET">GET /system/email_servers</a></strong><br>
Retrieves a list of all email servers.</li>
<li class="ulchildlink"><strong><a href="26.0--system-email_servers-POST">POST /system/email_servers</a></strong><br>
Creates a new email server.</li>
<li class="ulchildlink"><strong><a href="26.0--system-email_servers-email_server_id-DELETE">DELETE /system/email_servers/{email_server_id}</a></strong><br>
Deletes an email server.</li>
<li class="ulchildlink"><strong><a href="26.0--system-email_servers-email_server_id-GET">GET /system/email_servers/{email_server_id}</a></strong><br>
Retrieves an email server based on the supplied email server ID.</li>
<li class="ulchildlink"><strong><a href="26.0--system-email_servers-email_server_id-POST">POST /system/email_servers/{email_server_id}</a></strong><br>
Updates an existing email server.</li>
<li class="ulchildlink"><strong><a href="26.0--system-eula_acceptances-GET">GET /system/eula_acceptances</a></strong><br>
Retrieves the list of EULA acceptance statuses that the caller has permission to see.</li>
<li class="ulchildlink"><strong><a href="26.0--system-eula_acceptances-id-GET">GET /system/eula_acceptances/{id}</a></strong><br>
Retrieves an individual EULA Acceptance by id.</li>
<li class="ulchildlink"><strong><a href="26.0--system-eula_acceptances-id-POST">POST /system/eula_acceptances/{id}</a></strong><br>
Updates an individual EULA acceptance.</li>
<li class="ulchildlink"><strong><a href="26.0--system-eulas-GET">GET /system/eulas</a></strong><br>
Retrieves a list of EULAs.</li>
<li class="ulchildlink"><strong><a href="26.0--system-information-encodings-GET">GET /system/information/encodings</a></strong><br>
Retrieves the list of encodings that are supported by the system for event data..</li>
<li class="ulchildlink"><strong><a href="26.0--system-information-locales-GET">GET /system/information/locales</a></strong><br>
Retrieve Locales.</li>
<li class="ulchildlink"><strong><a href="26.0--system-server_connection_validator-POST">POST /system/server_connection_validator</a></strong><br>
Creates a server connection validator for the provided hostname and port, based           on the provided host ids.</li>
<li class="ulchildlink"><strong><a href="26.0--system-servers-GET">GET /system/servers</a></strong><br>
Retrieves a list of all server hosts in the deployment.</li>
<li class="ulchildlink"><strong><a href="26.0--system-servers-server_id-GET">GET /system/servers/{server_id}</a></strong><br>
Retrieves a server host based on the supplied server ID.</li>
<li class="ulchildlink"><strong><a href="26.0--system-servers-server_id-POST">POST /system/servers/{server_id}</a></strong><br>
Updates an existing server.</li>
<li class="ulchildlink"><strong><a href="26.0--system-servers-server_id-firewall_rules-GET">GET /system/servers/{server_id}/firewall_rules</a></strong><br>
Retrieves a list of access control firewall rules based on the supplied server ID.</li>
<li class="ulchildlink"><strong><a href="26.0--system-servers-server_id-firewall_rules-PUT">PUT /system/servers/{server_id}/firewall_rules</a></strong><br>
Sets the access control firewall rules based on the supplied server ID.</li>
<li class="ulchildlink"><strong><a href="26.0--system-servers-server_id-network_interfaces-bonded-GET">GET /system/servers/{server_id}/network_interfaces/bonded</a></strong><br>
Retrieves a list of the bonded network interfaces based on the supplied server ID.</li>
<li class="ulchildlink"><strong><a href="26.0--system-servers-server_id-network_interfaces-bonded-POST">POST /system/servers/{server_id}/network_interfaces/bonded</a></strong><br>
Creates a new bonded network interface.</li>
<li class="ulchildlink"><strong><a href="26.0--system-servers-server_id-network_interfaces-bonded-device_name-DELETE">DELETE /system/servers/{server_id}/network_interfaces/bonded/{device_name}</a></strong><br>
Removes a bonded network interface.</li>
<li class="ulchildlink"><strong><a href="26.0--system-servers-server_id-network_interfaces-bonded-device_name-POST">POST /system/servers/{server_id}/network_interfaces/bonded/{device_name}</a></strong><br>
Updates an existing bonded network interface.</li>
<li class="ulchildlink"><strong><a href="26.0--system-servers-server_id-network_interfaces-ethernet-GET">GET /system/servers/{server_id}/network_interfaces/ethernet</a></strong><br>
Retrieves a list of the ethernet network interfaces based on the supplied server ID.</li>
<li class="ulchildlink"><strong><a href="26.0--system-servers-server_id-network_interfaces-ethernet-device_name-POST">POST /system/servers/{server_id}/network_interfaces/ethernet/{device_name}</a></strong><br>
Updates an ethernet network interface based on the suppied server_Id and device_name.</li>
<li class="ulchildlink"><strong><a href="26.0--system-servers-server_id-system_time_settings-GET">GET /system/servers/{server_id}/system_time_settings</a></strong><br>
Retrieves the system time and time zone settings of a server host based on the supplied server ID.</li>
<li class="ulchildlink"><strong><a href="26.0--system-servers-server_id-system_time_settings-POST">POST /system/servers/{server_id}/system_time_settings</a></strong><br>
Sets the system time and time zone settings of to a server host. Services are restarted after the call and service interruptions will occur.</li>
<li class="ulchildlink"><strong><a href="26.0--system-servers-server_id-timezones-GET">GET /system/servers/{server_id}/timezones</a></strong><br>
Retrieves all the available time zones that can be set for a server.</li>
</ul>
</nav></aside></article>

