<!-- Source: https://github.com/binhnguyen143/qradar_api_26.0_docs/blob/master/c_rest_api_version260_staged_config_intro.html -->

<article role="article" aria-labelledby="c_rest_api_version260_staged_config_intro__title__1">
<h1 class="topictitle1" id="c_rest_api_version260_staged_config_intro__title__1">staged_config endpoints</h1>


<div class="body conbody"><p class="shortdesc">Use the references for REST API 26.0 staged_config endpoints.</p>
<p></p>
</div>

<aside role="complementary" aria-labelledby="c_rest_api_version260_staged_config_intro__title__1"><nav role="navigation">
<ul class="ullinks">
<li class="ulchildlink"><strong><a href="26.0--staged_config-access-security_profiles-GET">GET /staged_config/access/security_profiles</a></strong><br>
Get the list of staged security profiles available in the system.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-access-security_profiles-id-GET">GET /staged_config/access/security_profiles/{id}</a></strong><br>
Get a staged security profile by ID.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-access-user_delete_tasks-task_id-GET">GET /staged_config/access/user_delete_tasks/{task_id}</a></strong><br>
Retrieves the delete user task status.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-access-user_roles-GET">GET /staged_config/access/user_roles</a></strong><br>
Get the list of staged user roles available in the system.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-access-user_roles-id-GET">GET /staged_config/access/user_roles/{id}</a></strong><br>
Get a staged user role by ID.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-access-users-GET">GET /staged_config/access/users</a></strong><br>
Retrieves a list of all staged users.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-access-users-POST">POST /staged_config/access/users</a></strong><br>
Create a staged user.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-access-users-id-DELETE">DELETE /staged_config/access/users/{id}</a></strong><br>
Deletes a user from staging. To ensure safe deletion, dependencies are checked. This might take some time. An asynchronous task is started to do this check.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-access-users-id-GET">GET /staged_config/access/users/{id}</a></strong><br>
Retrieves a staged user.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-access-users-id-POST">POST /staged_config/access/users/{id}</a></strong><br>
Update a staged user.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-backup_and_restore-scheduled_backup_configurations-GET">GET /staged_config/backup_and_restore/scheduled_backup_configurations</a></strong><br>
Retrieves a list of the Staged Backup Configurations.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-backup_and_restore-scheduled_backup_configurations-id-GET">GET /staged_config/backup_and_restore/scheduled_backup_configurations/{id}</a></strong><br>
Retrieves a Staged Backup Configuration by ID.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-backup_and_restore-scheduled_backup_configurations-id-POST">POST /staged_config/backup_and_restore/scheduled_backup_configurations/{id}</a></strong><br>
Updates a Staged Backup Configuration.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-certificates-certificate_signing_request-GET">GET /staged_config/certificates/certificate_signing_request</a></strong><br>
List of Certificate Signing Request (CSR) metadata that is stored in the certificate_signing_request database table.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-certificates-certificate_signing_request-POST">POST /staged_config/certificates/certificate_signing_request</a></strong><br>
Creates a new Certificate Signing Request (CSR) file. A private key is generated and used to create the CSR file. The private key is kept secure on the Console. Use the GET call to download the CSR file.  You must have System Administrator or Security Administrator permissions to use this endpoint.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-certificates-certificate_signing_request-id-DELETE">DELETE /staged_config/certificates/certificate_signing_request/{id}</a></strong><br>
Deletes the Certificate Signing Request (CSR) resource.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-certificates-certificate_signing_request-id-GET">GET /staged_config/certificates/certificate_signing_request/{id}</a></strong><br>
Download the generated Certificate Signing Request (CSR) file.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-certificates-end_certificates-GET">GET /staged_config/certificates/end_certificates</a></strong><br>
Gets the list of uploaded certificates from the staged area. You must have System Administrator, Security Administrator, Manage Log Sources, or WinCollect permissions to use this endpoint.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-certificates-end_certificates-POST">POST /staged_config/certificates/end_certificates</a></strong><br>
Use this endpoint to create a new certificate resource on the Console.  This endpoint creates a keystore file that contains the supplied security objects.  You must have System Administrator or Security Administrator permissions to use this endpoint. An administrator must deploy the configuration change.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-certificates-end_certificates-id-DELETE">DELETE /staged_config/certificates/end_certificates/{id}</a></strong><br>
Marks the certificate for deletion, but doesn't immediately remove it. After this request, the value of the certificate's <strong>Status</strong> field is change to DELETE_PENDING. To remove the certificate from the console and managed hosts, you must deploy the change after invoking this API. You must have System Administrator or Security Administrator permissions to use this endpoint. </li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-certificates-end_certificates-id-GET">GET /staged_config/certificates/end_certificates/{id}</a></strong><br>
Gets information about a specific certificate, as specified by the certificate ID. You must have System Administrator, Security Administrator, Manage Log Sources, or WinCollect permissions to use this endpoint.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-certificates-end_certificates-id-POST">POST /staged_config/certificates/end_certificates/{id}</a></strong><br>
Use this endpoint to update an existing certificate resource. The ID that is specified in the URL path indicates the target resource to be modified. The parameter to be modified on the target resource is included in the  body as a JSON object, with the new data value. The endpoint updates only the specified parameters. Empty values or missing parameters are ignored. You must have System Administrator or Security Administrator permissions to use this endpoint. After the certificate resource is updated, an administrator must deploy the updated Keystore file.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-certificates-root_certificates-GET">GET /staged_config/certificates/root_certificates</a></strong><br>
Gets the list of all of the root certificates that are uploaded. You must have System Administrator or Security Administrator permissions to use this endpoint.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-certificates-root_certificates-POST">POST /staged_config/certificates/root_certificates</a></strong><br>
Uploads a new single root certificate to the staged configuration folder on the Console.    This API enables the deployment of new root certificates to managed hosts, which enables the TLS handshake between a managed host and a destination device.  The following steps are required to push the root certificate to the managed host:  </li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-certificates-root_certificates-id-DELETE">DELETE /staged_config/certificates/root_certificates/{id}</a></strong><br>
Deletes a certificate from the staged configuration folder on the Console, but does not remove the certificate from the managed host. To remove the certificate from managed hosts, invoke this API and then deploy the configuration changes. You must have System Administrator permissions to use this endpoint.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-certificates-root_certificates-id-GET">GET /staged_config/certificates/root_certificates/{id}</a></strong><br>
Gets details of an uploaded root certificate, as specified by the ID. You must have System Administrator or Security Administrator permissions to use this endpoint.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-deploy_status-GET">GET /staged_config/deploy_status</a></strong><br>
Retrieves the status of a deploy in progress.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-deploy_status-POST">POST /staged_config/deploy_status</a></strong><br>
Executes a deploy.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-deployment-hosts-GET">GET /staged_config/deployment/hosts</a></strong><br>
Retrieves a list of all staged hosts.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-deployment-hosts-id-GET">GET /staged_config/deployment/hosts/{id}</a></strong><br>
Retrieves a staged host by ID. The Host object has the following fields:</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-deployment-hosts-id-tunnels-GET">GET /staged_config/deployment/hosts/{id}/tunnels</a></strong><br>
Gets the list of tunnels for the host.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-deployment-hosts-id-tunnels-name-POST">POST /staged_config/deployment/hosts/{id}/tunnels/{name}</a></strong><br>
Updates a tunnel by host ID and tunnel name.  The update is in the staged configuration and a deployment is needed.      The only editable field is reverse_source. The default is false and can be set to true.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-flow-applications-active_applications-GET">GET /staged_config/flow/applications/active_applications</a></strong><br>
Gets the list of active flow applications that are in the staged configuration area.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-flow-applications-active_applications-POST">POST /staged_config/flow/applications/active_applications</a></strong><br>
Create a new active flow application in the staged configuration area.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-flow-applications-active_applications-id-DELETE">DELETE /staged_config/flow/applications/active_applications/{id}</a></strong><br>
Removes the active flow application from the staged configuration area, as specified by the application ID.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-flow-applications-active_applications-id-GET">GET /staged_config/flow/applications/active_applications/{id}</a></strong><br>
Gets an individual active flow application that is in the staged configuration area, as specified by the application ID.    Active applications are flow applications that are currently in-use by the system. Active applications that are in the staged configuration area are not yet deployed.  Changes or modifications to a flow application should always be made to the active applications list. Do not update the default applications.    You must have System Administrator or Security Administrator permissions to use this endpoint.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-flow-applications-active_applications-id-POST">POST /staged_config/flow/applications/active_applications/{id}</a></strong><br>
Updates an active flow application that is in the staged configuration area, as specified by the application ID.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-remote_networks-GET">GET /staged_config/remote_networks</a></strong><br>
Retrieves a list of staged remote networks.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-remote_networks-POST">POST /staged_config/remote_networks</a></strong><br>
Adds a new staged remote network.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-remote_networks-network_id-DELETE">DELETE /staged_config/remote_networks/{network_id}</a></strong><br>
Deletes an existing staged remote network.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-remote_networks-network_id-GET">GET /staged_config/remote_networks/{network_id}</a></strong><br>
Retrieves a staged remote network by ID.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-remote_networks-network_id-POST">POST /staged_config/remote_networks/{network_id}</a></strong><br>
Updates an existing staged remote network.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-remote_services-GET">GET /staged_config/remote_services</a></strong><br>
Retrieves a list of staged remote services.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-remote_services-POST">POST /staged_config/remote_services</a></strong><br>
Adds a staged remote service.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-remote_services-service_id-DELETE">DELETE /staged_config/remote_services/{service_id}</a></strong><br>
Deletes an existing staged remote service.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-remote_services-service_id-GET">GET /staged_config/remote_services/{service_id}</a></strong><br>
Retrieves a staged remote service by ID.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-remote_services-service_id-POST">POST /staged_config/remote_services/{service_id}</a></strong><br>
Updates an existing staged remote service.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-yara_rules-DELETE">DELETE /staged_config/yara_rules</a></strong><br>
Deletes all Yara rules from the QRadar system.</li>
<li class="ulchildlink"><strong><a href="26.0--staged_config-yara_rules-PUT">PUT /staged_config/yara_rules</a></strong><br>
Uploads the supplied Yara rule file to the QRadar system.  If the provided Yara file is empty - all rules are deleted from the system.</li>
</ul>
</nav></aside></article>

