<!-- Source: https://github.com/binhnguyen143/qradar_api_26.0_docs/blob/master/c_rest_api_version260_reference_data_intro.html -->

<article role="article" aria-labelledby="c_rest_api_version260_reference_data_intro__title__1">
<h1 class="topictitle1" id="c_rest_api_version260_reference_data_intro__title__1">reference_data endpoints</h1>


<div class="body conbody"><p class="shortdesc">Use the references for REST API 26.0 reference_data endpoints.</p>
<p></p>
</div>

<aside role="complementary" aria-labelledby="c_rest_api_version260_reference_data_intro__title__1"><nav role="navigation">
<ul class="ullinks">
<li class="ulchildlink"><strong><a href="26.0--reference_data-map_delete_tasks-task_id-GET">GET /reference_data/map_delete_tasks/{task_id}</a></strong><br>
Retrieves the delete reference data map task status.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-map_dependent_tasks-task_id-GET">GET /reference_data/map_dependent_tasks/{task_id}</a></strong><br>
Retrieves the dependent reference data map task status.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-map_dependent_tasks-task_id-POST">POST /reference_data/map_dependent_tasks/{task_id}</a></strong><br>
Cancels the dependent reference data map task.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-map_dependent_tasks-task_id-results-GET">GET /reference_data/map_dependent_tasks/{task_id}/results</a></strong><br>
Retrieves the reference data map dependent task results.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-map_of_sets-GET">GET /reference_data/map_of_sets</a></strong><br>
Retrieve a list of all reference map of sets.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-map_of_sets-POST">POST /reference_data/map_of_sets</a></strong><br>
Create a new reference map of sets.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-map_of_sets-bulk_load-name-POST">POST /reference_data/map_of_sets/bulk_load/{name}</a></strong><br>
Adds or updates data in a reference map of sets.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-map_of_sets-bulk_load-namespace-name-domain_id-POST">POST /reference_data/map_of_sets/bulk_load/{namespace}/{name}/{domain_id}</a></strong><br>
Adds or updates data in a reference map of sets.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-map_of_sets-name-DELETE">DELETE /reference_data/map_of_sets/{name}</a></strong><br>
Removes a map of sets or purges its contents.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-map_of_sets-name-GET">GET /reference_data/map_of_sets/{name}</a></strong><br>
Return the reference map of sets identified by name.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-map_of_sets-name-POST">POST /reference_data/map_of_sets/{name}</a></strong><br>
Add or update an element in a reference map of sets.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-map_of_sets-name-dependents-GET">GET /reference_data/map_of_sets/{name}/dependents</a></strong><br>
Retrieves the objects that depend on the reference data map of sets.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-map_of_sets-name-description-POST">POST /reference_data/map_of_sets/{name}/description</a></strong><br>
Add or update description a reference map of sets.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-map_of_sets-name-key-DELETE">DELETE /reference_data/map_of_sets/{name}/{key}</a></strong><br>
Remove a value from a reference map of sets.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-map_of_sets_delete_tasks-task_id-GET">GET /reference_data/map_of_sets_delete_tasks/{task_id}</a></strong><br>
Retrieves the delete reference data map of sets task status.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-map_of_sets_dependent_tasks-task_id-GET">GET /reference_data/map_of_sets_dependent_tasks/{task_id}</a></strong><br>
Retrieves the dependent reference data map of sets task status.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-map_of_sets_dependent_tasks-task_id-POST">POST /reference_data/map_of_sets_dependent_tasks/{task_id}</a></strong><br>
Cancels the dependent reference data map of sets task.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-map_of_sets_dependent_tasks-task_id-results-GET">GET /reference_data/map_of_sets_dependent_tasks/{task_id}/results</a></strong><br>
Retrieves the reference data map of sets dependent task results.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-maps-GET">GET /reference_data/maps</a></strong><br>
Retrieve a list of all reference maps.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-maps-POST">POST /reference_data/maps</a></strong><br>
Create a new reference map.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-maps-bulk_load-name-POST">POST /reference_data/maps/bulk_load/{name}</a></strong><br>
Adds or updates data in a reference map.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-maps-bulk_load-namespace-name-domain_id-POST">POST /reference_data/maps/bulk_load/{namespace}/{name}/{domain_id}</a></strong><br>
Adds or updates data in a reference map.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-maps-name-DELETE">DELETE /reference_data/maps/{name}</a></strong><br>
Removes a reference map or purges its contents.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-maps-name-GET">GET /reference_data/maps/{name}</a></strong><br>
Retrieve the reference map identified by name.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-maps-name-POST">POST /reference_data/maps/{name}</a></strong><br>
Add or update an element in a reference map.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-maps-name-dependents-GET">GET /reference_data/maps/{name}/dependents</a></strong><br>
Retrieves the objects that depend on the reference data map.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-maps-name-description-POST">POST /reference_data/maps/{name}/description</a></strong><br>
Add or update description a reference map.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-maps-name-key-DELETE">DELETE /reference_data/maps/{name}/{key}</a></strong><br>
Remove a value from a reference map.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-sets-GET">GET /reference_data/sets DEPRECATED</a></strong><br>
Retrieve a list of all reference sets.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-sets-POST">POST /reference_data/sets DEPRECATED</a></strong><br>
Create a new reference set.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-sets-bulk_load-namespace-name-domain_id-POST">POST /reference_data/sets/bulk_load/{namespace}/{name}/{domain_id} DEPRECATED</a></strong><br>
Add or update data in a reference set.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-sets-name-DELETE">DELETE /reference_data/sets/{name} DEPRECATED</a></strong><br>
Removes a reference set or purges its contents.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-sets-name-GET">GET /reference_data/sets/{name} DEPRECATED</a></strong><br>
Retrieve the reference set identified by name.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-sets-name-POST">POST /reference_data/sets/{name} DEPRECATED</a></strong><br>
Add or update an element in a reference set.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-sets-name-value-DELETE">DELETE /reference_data/sets/{name}/{value} DEPRECATED</a></strong><br>
Remove a value from a reference set.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-tables-GET">GET /reference_data/tables</a></strong><br>
Retrieve a list of all reference tables.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-tables-POST">POST /reference_data/tables</a></strong><br>
Create a new reference table.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-tables-bulk_load-name-POST">POST /reference_data/tables/bulk_load/{name}</a></strong><br>
Adds or updates data in a reference table.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-tables-bulk_load-namespace-name-domain_id-POST">POST /reference_data/tables/bulk_load/{namespace}/{name}/{domain_id}</a></strong><br>
Adds or updates data in a reference table.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-tables-name-DELETE">DELETE /reference_data/tables/{name}</a></strong><br>
Remove a reference table or purge its contents.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-tables-name-GET">GET /reference_data/tables/{name}</a></strong><br>
Return the reference table identified by name.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-tables-name-POST">POST /reference_data/tables/{name}</a></strong><br>
Add or update an element in a reference table.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-tables-name-dependents-GET">GET /reference_data/tables/{name}/dependents</a></strong><br>
Find the objects that depend on the Reference Data Tables</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-tables-name-description-POST">POST /reference_data/tables/{name}/description</a></strong><br>
Add or update description for a reference table.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-tables-name-outer_key-inner_key-DELETE">DELETE /reference_data/tables/{name}/{outer_key}/{inner_key}</a></strong><br>
Remove a value from a reference table.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-tables_delete_tasks-task_id-GET">GET /reference_data/tables_delete_tasks/{task_id}</a></strong><br>
Retrieve the delete the Reference Data Tables task status.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-tables_dependent_tasks-task_id-GET">GET /reference_data/tables_dependent_tasks/{task_id}</a></strong><br>
Retrieve the dependent the Reference Data Tables task status.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-tables_dependent_tasks-task_id-POST">POST /reference_data/tables_dependent_tasks/{task_id}</a></strong><br>
Cancel the dependent the Reference Data Tables task.</li>
<li class="ulchildlink"><strong><a href="26.0--reference_data-tables_dependent_tasks-task_id-results-GET">GET /reference_data/tables_dependent_tasks/{task_id}/results</a></strong><br>
Retrieve the Reference Data Tables Dependent Task Results</li>
</ul>
</nav></aside></article>

