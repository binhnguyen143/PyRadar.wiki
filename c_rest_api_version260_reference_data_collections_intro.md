<!-- Source: https://github.com/binhnguyen143/qradar_api_26.0_docs/blob/master/c_rest_api_version260_reference_data_collections_intro.html -->

<article role="article" aria-labelledby="c_rest_api_version260_reference_data_collections_intro__title__1">
<h1 class="topictitle1" id="c_rest_api_version260_reference_data_collections_intro__title__1">reference_data_collections endpoints</h1>


<div class="body conbody"><p class="shortdesc">Use the references for REST API 26.0 reference_data_collections endpoints.</p>
<p></p>
</div>

<aside role="complementary" aria-labelledby="c_rest_api_version260_reference_data_collections_intro__title__1"><nav role="navigation">
<ul class="ullinks">
<li class="ulchildlink"><strong><a href="26.0--reference_data_collections-set_bulk_update_tasks-task_status_id-GET">GET /reference_data_collections/set_bulk_update_tasks/{task_status_id}</a></strong><br>
Get the Bulk Update status</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data_collections-set_bulk_update_tasks-task_status_id-results-GET">GET /reference_data_collections/set_bulk_update_tasks/{task_status_id}/results</a></strong><br>
Get the results of the Bulk Update task</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data_collections-set_delete_tasks-task_status_id-GET">GET /reference_data_collections/set_delete_tasks/{task_status_id}</a></strong><br>
Get results of the asynchronous delete Set task</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data_collections-set_dependents_tasks-task_status_id-GET">GET /reference_data_collections/set_dependents_tasks/{task_status_id}</a></strong><br>
Get the status of the Get Dependents task</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data_collections-set_dependents_tasks-task_status_id-POST">POST /reference_data_collections/set_dependents_tasks/{task_status_id}</a></strong><br>
Cancel the Get Dependents request</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data_collections-set_dependents_tasks-task_status_id-results-GET">GET /reference_data_collections/set_dependents_tasks/{task_status_id}/results</a></strong><br>
Get the results of the Get Dependents task</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data_collections-set_entries-GET">GET /reference_data_collections/set_entries</a></strong><br>
Get a list of set entries which match a search criteria.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data_collections-set_entries-PATCH">PATCH /reference_data_collections/set_entries</a></strong><br>
Perform asynchronous bulk update - series of add and updates</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data_collections-set_entries-POST">POST /reference_data_collections/set_entries</a></strong><br>
Create an entry within a set</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data_collections-set_entries-id-DELETE">DELETE /reference_data_collections/set_entries/{id}</a></strong><br>
Delete a set entry</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data_collections-set_entries-id-GET">GET /reference_data_collections/set_entries/{id}</a></strong><br>
Get a set entry</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data_collections-set_entries-id-POST">POST /reference_data_collections/set_entries/{id}</a></strong><br>
Update a Set Entry given the properties based in the body DTO. Only the notes field  can be modified in an existing entry. The source and last_seen timestamp will be updated  automatically.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data_collections-sets-GET">GET /reference_data_collections/sets</a></strong><br>
Get a list of set meta data information based on search criteria</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data_collections-sets-POST">POST /reference_data_collections/sets</a></strong><br>
Create a set given the properties based in the body DTO</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data_collections-sets-id-DELETE">DELETE /reference_data_collections/sets/{id}</a></strong><br>
Delete a set by starting an asynchronous task</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data_collections-sets-id-GET">GET /reference_data_collections/sets/{id}</a></strong><br>
Get the meta data information for a specific set</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data_collections-sets-id-POST">POST /reference_data_collections/sets/{id}</a></strong><br>
Update a Set given the properties based in the body DTO</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data_collections-sets-id-dependents-GET">GET /reference_data_collections/sets/{id}/dependents</a></strong><br>
Create an asynchronous task to get the dependents of a Set</li>
</ul>
</nav></aside></article>

