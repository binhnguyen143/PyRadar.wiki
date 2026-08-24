<!-- Source: https://github.com/binhnguyen143/qradar_api_26.0_docs/blob/master/c_rest_api_version260_ariel_intro.html -->

<article role="article" aria-labelledby="c_rest_api_version260_ariel_intro__title__1">
<h1 class="topictitle1" id="c_rest_api_version260_ariel_intro__title__1">ariel endpoints</h1>


<div class="body conbody"><p class="shortdesc">Use the references for REST API 26.0 ariel endpoints.</p>
<p></p>
</div>

<aside role="complementary" aria-labelledby="c_rest_api_version260_ariel_intro__title__1"><nav role="navigation">
<ul class="ullinks">
<li class="ulchildlink"><strong><a href="26.0--ariel-databases-GET">GET /ariel/databases</a></strong><br>
Retrieves a list of available Ariel database names</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-databases-database_name-GET">GET /ariel/databases/{database_name}</a></strong><br>
Retrieve the columns that are defined for a specific Ariel database.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-event_saved_search_groups-GET">GET /ariel/event_saved_search_groups</a></strong><br>
Retrieves a list the event Ariel saved search groups.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-event_saved_search_groups-group_id-DELETE">DELETE /ariel/event_saved_search_groups/{group_id}</a></strong><br>
Deletes an event Ariel saved search group.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-event_saved_search_groups-group_id-GET">GET /ariel/event_saved_search_groups/{group_id}</a></strong><br>
Retrieves an event Ariel saved search group.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-event_saved_search_groups-group_id-POST">POST /ariel/event_saved_search_groups/{group_id}</a></strong><br>
Updates the owner of an event Ariel saved search group.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-flow_saved_search_groups-GET">GET /ariel/flow_saved_search_groups</a></strong><br>
Retrieves a list of flow Ariel saved search groups.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-flow_saved_search_groups-group_id-DELETE">DELETE /ariel/flow_saved_search_groups/{group_id}</a></strong><br>
Deletes a flow Ariel saved search group.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-flow_saved_search_groups-group_id-GET">GET /ariel/flow_saved_search_groups/{group_id}</a></strong><br>
Retrieves a flow Ariel saved search group.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-flow_saved_search_groups-group_id-POST">POST /ariel/flow_saved_search_groups/{group_id}</a></strong><br>
Updates the owner of a flow Ariel saved search group.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-flow_vlans-GET">GET /ariel/flow_vlans</a></strong><br>
Retrieves a list of available flow VLAN IDs in the Ariel database.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-flow_vlans-POST">POST /ariel/flow_vlans</a></strong><br>
Creates a new flow VLAN field as specified by input parameters.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-flow_vlans-id-DELETE">DELETE /ariel/flow_vlans/{id}</a></strong><br>
Deletes a flow VLAN ID with specified enterprise and customer VLAN ID's and removes any associated domain mappings.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-flow_vlans-id-GET">GET /ariel/flow_vlans/{id}</a></strong><br>
Retrieves a flow VLAN ID object by VLAN ID.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-functions-GET">GET /ariel/functions</a></strong><br>
Retrieves AQL Functions for given .</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-functions-function_name-GET">GET /ariel/functions/{function_name}</a></strong><br>
Retrieves AQL Function with given name for a given database.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-lookups-GET">GET /ariel/lookups</a></strong><br>
Retrieves a list of all tagged field lookups.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-lookups-POST">POST /ariel/lookups</a></strong><br>
Creates a new tagged field lookup.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-lookups-name-DELETE">DELETE /ariel/lookups/{name}</a></strong><br>
Deletes a tagged field lookup with particular name.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-lookups-name-GET">GET /ariel/lookups/{name}</a></strong><br>
Retrieves a tagged field lookup by name.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-lookups-name-POST">POST /ariel/lookups/{name}</a></strong><br>
Updates a tagged field lookup with particular name.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-parser_keywords-GET">GET /ariel/parser_keywords</a></strong><br>
Retrieves keywords applicable to AQL Parser.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-processors-aql_metadata-POST">POST /ariel/processors/aql_metadata</a></strong><br>
Parses the AQL query expression and returns metadata for this query</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-saved_search_delete_tasks-task_id-GET">GET /ariel/saved_search_delete_tasks/{task_id}</a></strong><br>
Retrieves the delete the Ariel saved search task status.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-saved_search_dependent_tasks-task_id-GET">GET /ariel/saved_search_dependent_tasks/{task_id}</a></strong><br>
Retrieves the dependent the Ariel saved search task status.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-saved_search_dependent_tasks-task_id-POST">POST /ariel/saved_search_dependent_tasks/{task_id}</a></strong><br>
Cancels the dependent Ariel saved search task.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-saved_search_dependent_tasks-task_id-results-GET">GET /ariel/saved_search_dependent_tasks/{task_id}/results</a></strong><br>
Retrieves the Ariel saved search dependent task results.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-saved_searches-GET">GET /ariel/saved_searches</a></strong><br>
Retrieves a list of Ariel saved searches.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-saved_searches-id-DELETE">DELETE /ariel/saved_searches/{id}</a></strong><br>
Deletes an Ariel saved search. To ensure safe deletion, a dependency check is carried out. The check might take some time. An asynchronous task is started to do this check.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-saved_searches-id-GET">GET /ariel/saved_searches/{id}</a></strong><br>
Retrieves an Ariel saved search.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-saved_searches-id-POST">POST /ariel/saved_searches/{id}</a></strong><br>
Updates the Ariel saved search.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-saved_searches-id-dependents-GET">GET /ariel/saved_searches/{id}/dependents</a></strong><br>
Retrieves the objects that depend on the Ariel saved search.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-searches-GET">GET /ariel/searches</a></strong><br>
Retrieves the list of Ariel searches. Search IDs for completed and active searches are returned.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-searches-POST">POST /ariel/searches</a></strong><br>
Create a new asynchronous Ariel search.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-searches-search_id-DELETE">DELETE /ariel/searches/{search_id}</a></strong><br>
Deletes an Ariel search.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-searches-search_id-GET">GET /ariel/searches/{search_id}</a></strong><br>
Retrieves information about an Ariel search.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-searches-search_id-POST">POST /ariel/searches/{search_id}</a></strong><br>
Updates an Ariel search.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-searches-search_id-metadata-GET">GET /ariel/searches/{search_id}/metadata</a></strong><br>
Retrieve the columns that are defined for a specific Ariel search id.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-searches-search_id-results-GET">GET /ariel/searches/{search_id}/results</a></strong><br>
Retrieves search results in the requested format.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-taggedfieldcategories-GET">GET /ariel/taggedfieldcategories</a></strong><br>
Gets the list of categories for tagged fields.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-taggedfieldcategories-POST">POST /ariel/taggedfieldcategories</a></strong><br>
Creates a new category for tagged fields. To use this endpoint, you must have System Administrator or Security Admin permissions.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-taggedfieldcategories-id-DELETE">DELETE /ariel/taggedfieldcategories/{id}</a></strong><br>
Removes the category for tagged fields from the system. To use this endpoint, you must have System Administrator or Security Admin permissions.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-taggedfieldcategories-id-GET">GET /ariel/taggedfieldcategories/{id}</a></strong><br>
Gets a category for tagged fields.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-taggedfieldcategories-id-POST">POST /ariel/taggedfieldcategories/{id}</a></strong><br>
Updates a category for tagged fields. To use this endpoint, you must have System Administrator or Security Admin permissions.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-taggedfields-GET">GET /ariel/taggedfields</a></strong><br>
Gets the list of tagged fields.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-taggedfields-POST">POST /ariel/taggedfields</a></strong><br>
Creates a new tagged field. To use this endpoint, you must have System Administrator or Security Admin permissions.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-taggedfields-id-DELETE">DELETE /ariel/taggedfields/{id}</a></strong><br>
Removes a tagged field from the system. To use this endpoint, you must have System Administrator or Security Admin permissions.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-taggedfields-id-GET">GET /ariel/taggedfields/{id}</a></strong><br>
Gets an individual tagged field.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-taggedfields-id-POST">POST /ariel/taggedfields/{id}</a></strong><br>
Updates a tagged field specified by an id. You must have the ADMIN | SAASADMIN capability to use this endpoint.</li>
<li class="ulchildlink"><strong><a href="26.0--ariel-validators-aql-POST">POST /ariel/validators/aql</a></strong><br>
Validates the AQL query expression.</li>
</ul>
</nav></aside></article>

