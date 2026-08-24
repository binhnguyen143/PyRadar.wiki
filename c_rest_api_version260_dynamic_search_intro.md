<!-- Source: https://github.com/binhnguyen143/qradar_api_26.0_docs/blob/master/c_rest_api_version260_dynamic_search_intro.html -->

<article role="article" aria-labelledby="c_rest_api_version260_dynamic_search_intro__title__1">
<h1 class="topictitle1" id="c_rest_api_version260_dynamic_search_intro__title__1">dynamic_search endpoints</h1>


<div class="body conbody"><p class="shortdesc">Use the references for REST API 26.0 dynamic_search endpoints.</p>
<p></p>
</div>

<aside role="complementary" aria-labelledby="c_rest_api_version260_dynamic_search_intro__title__1"><nav role="navigation">
<ul class="ullinks">
<li class="ulchildlink"><strong><a href="26.0--dynamic_search-saved_queries-GET">GET /dynamic_search/saved_queries</a></strong><br>
Returns a list of all queries to which the caller has access.</li>
<li class="ulchildlink"><strong><a href="26.0--dynamic_search-saved_queries-POST">POST /dynamic_search/saved_queries</a></strong><br>
Creates a query to be saved for use in dynamic searches. A query represents a request for data. Queries are not the same as searches, which are the results of a request for data. The benefit of saving a query is that it may be referenced in dynamic searches and can be reused.</li>
<li class="ulchildlink"><strong><a href="26.0--dynamic_search-saved_queries-id-DELETE">DELETE /dynamic_search/saved_queries/{id}</a></strong><br>
Removes the specified query from the system.</li>
<li class="ulchildlink"><strong><a href="26.0--dynamic_search-saved_queries-id-GET">GET /dynamic_search/saved_queries/{id}</a></strong><br>
Returns a single query with the specified ID. The caller must have access to the query.</li>
<li class="ulchildlink"><strong><a href="26.0--dynamic_search-schemas-GET">GET /dynamic_search/schemas</a></strong><br>
Gets the list of all schemas available to the user.</li>
<li class="ulchildlink"><strong><a href="26.0--dynamic_search-schemas-name-GET">GET /dynamic_search/schemas/{name}</a></strong><br>
Gets the list of all schemas available to the user.</li>
<li class="ulchildlink"><strong><a href="26.0--dynamic_search-schemas-name-fields-GET">GET /dynamic_search/schemas/{name}/fields</a></strong><br>
Gets the list of all available Fields</li>
<li class="ulchildlink"><strong><a href="26.0--dynamic_search-schemas-name-functions-GET">GET /dynamic_search/schemas/{name}/functions</a></strong><br>
Gets the list of all available Functions</li>
<li class="ulchildlink"><strong><a href="26.0--dynamic_search-schemas-name-operators-GET">GET /dynamic_search/schemas/{name}/operators</a></strong><br>
Gets the list of all available relational Operators</li>
<li class="ulchildlink"><strong><a href="26.0--dynamic_search-searches-GET">GET /dynamic_search/searches</a></strong><br>
Gets the list of all searches performed by this user.</li>
<li class="ulchildlink"><strong><a href="26.0--dynamic_search-searches-POST">POST /dynamic_search/searches</a></strong><br>
Posts a search to be performed by the service.</li>
<li class="ulchildlink"><strong><a href="26.0--dynamic_search-searches-handle-DELETE">DELETE /dynamic_search/searches/{handle}</a></strong><br>
Deletes a search and any stored results.</li>
<li class="ulchildlink"><strong><a href="26.0--dynamic_search-searches-handle-GET">GET /dynamic_search/searches/{handle}</a></strong><br>
Gets the specific search performed by this user.</li>
<li class="ulchildlink"><strong><a href="26.0--dynamic_search-searches-handle-results-GET">GET /dynamic_search/searches/{handle}/results</a></strong><br>
Gets the specific search performed by this user.</li>
</ul>
</nav></aside></article>

