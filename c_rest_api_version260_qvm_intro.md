<!-- Source: https://github.com/binhnguyen143/qradar_api_26.0_docs/blob/master/c_rest_api_version260_qvm_intro.html -->

<article role="article" aria-labelledby="c_rest_api_version260_qvm_intro__title__1">
<h1 class="topictitle1" id="c_rest_api_version260_qvm_intro__title__1">qvm endpoints</h1>


<div class="body conbody"><p class="shortdesc">Use the references for REST API 26.0 qvm endpoints.</p>
<p></p>
</div>

<aside role="complementary" aria-labelledby="c_rest_api_version260_qvm_intro__title__1"><nav role="navigation">
<ul class="ullinks">
<li class="ulchildlink"><strong><a href="26.0--qvm-assets-GET">GET /qvm/assets</a></strong><br>
List the assets with discovered vulnerabilities present in the asset model.  The response will contain all available RESTful resources</li>
<li class="ulchildlink"><strong><a href="26.0--qvm-filters-GET">GET /qvm/filters</a></strong><br>
Get a list of the allowable filters that can be used or applied against the: </li>
<li class="ulchildlink"><strong><a href="26.0--qvm-network-GET">GET /qvm/network</a></strong><br>
List the networks present in the asset model with vulnerabilities present.  The response will contain all available RESTful resources</li>
<li class="ulchildlink"><strong><a href="26.0--qvm-openservices-GET">GET /qvm/openservices</a></strong><br>
List the openservices present in the asset model with vulnerabilities present.  The response will contain all available RESTful resources</li>
<li class="ulchildlink"><strong><a href="26.0--qvm-saved_search_groups-GET">GET /qvm/saved_search_groups</a></strong><br>
Retrieves a list of vulnerability saved search groups.</li>
<li class="ulchildlink"><strong><a href="26.0--qvm-saved_search_groups-group_id-DELETE">DELETE /qvm/saved_search_groups/{group_id}</a></strong><br>
Deletes a vulnerability saved search group.</li>
<li class="ulchildlink"><strong><a href="26.0--qvm-saved_search_groups-group_id-GET">GET /qvm/saved_search_groups/{group_id}</a></strong><br>
Retrieves a vulnerability saved search group.</li>
<li class="ulchildlink"><strong><a href="26.0--qvm-saved_search_groups-group_id-POST">POST /qvm/saved_search_groups/{group_id}</a></strong><br>
Updates the owner of an vulnerability saved search group.</li>
<li class="ulchildlink"><strong><a href="26.0--qvm-saved_searches-GET">GET /qvm/saved_searches</a></strong><br>
Retrieves a list of  vulnerability instance saved searches.</li>
<li class="ulchildlink"><strong><a href="26.0--qvm-saved_searches-saved_search_id-DELETE">DELETE /qvm/saved_searches/{saved_search_id}</a></strong><br>
Deletes a vulnerability saved search.</li>
<li class="ulchildlink"><strong><a href="26.0--qvm-saved_searches-saved_search_id-GET">GET /qvm/saved_searches/{saved_search_id}</a></strong><br>
Retrieves a vulnerability instance saved search.</li>
<li class="ulchildlink"><strong><a href="26.0--qvm-saved_searches-saved_search_id-POST">POST /qvm/saved_searches/{saved_search_id}</a></strong><br>
Updates the vulnerability saved search owner only.</li>
<li class="ulchildlink"><strong><a href="26.0--qvm-saved_searches-saved_search_id-vuln_instances-GET">GET /qvm/saved_searches/{saved_search_id}/vuln_instances</a></strong><br>
Creates the Vulnerability Instances search. This search will return a maximum of 100,000 results.</li>
<li class="ulchildlink"><strong><a href="26.0--qvm-saved_searches-vuln_instances-task_id-results-assets-GET">GET /qvm/saved_searches/vuln_instances/{task_id}/results/assets</a></strong><br>
Lists the Vulnerability Instances assets that are returned from the vulnerability instance saved search.</li>
<li class="ulchildlink"><strong><a href="26.0--qvm-saved_searches-vuln_instances-task_id-results-vuln_instances-GET">GET /qvm/saved_searches/vuln_instances/{task_id}/results/vuln_instances</a></strong><br>
Lists the Vulnerability Instances returned from a vulnerability instance saved search.</li>
<li class="ulchildlink"><strong><a href="26.0--qvm-saved_searches-vuln_instances-task_id-results-vulnerabilities-GET">GET /qvm/saved_searches/vuln_instances/{task_id}/results/vulnerabilities</a></strong><br>
List the Vulnerability Instances vulnerabilities returned from the saved search.</li>
<li class="ulchildlink"><strong><a href="26.0--qvm-saved_searches-vuln_instances-task_id-status-GET">GET /qvm/saved_searches/vuln_instances/{task_id}/status</a></strong><br>
Retrieves the current status of a vulnerability instance search that was initiated.</li>
<li class="ulchildlink"><strong><a href="26.0--qvm-saved_searches-vuln_instances-task_id-status-POST">POST /qvm/saved_searches/vuln_instances/{task_id}/status</a></strong><br>
Updates the status of a vulnerability instance saved search.</li>
<li class="ulchildlink"><strong><a href="26.0--qvm-tickets-assign-POST">POST /qvm/tickets/assign</a></strong><br>
Update the remediation ticket for the assigned vulnerability</li>
<li class="ulchildlink"><strong><a href="26.0--qvm-vulns-GET">GET /qvm/vulns</a></strong><br>
List the Vulnerabilities present in the asset model.  The response will contain all available RESTful resources</li>
</ul>
</nav></aside></article>

