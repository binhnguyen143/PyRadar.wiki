<!-- Source: https://github.com/binhnguyen143/qradar_api_26.0_docs/blob/master/c_rest_api_version260_qni_intro.html -->

<article role="article" aria-labelledby="c_rest_api_version260_qni_intro__title__1">
<h1 class="topictitle1" id="c_rest_api_version260_qni_intro__title__1">qni endpoints</h1>


<div class="body conbody"><p class="shortdesc">Use the references for REST API 26.0 qni endpoints.</p>
<p></p>
</div>

<aside role="complementary" aria-labelledby="c_rest_api_version260_qni_intro__title__1"><nav role="navigation">
<ul class="ullinks">
<li class="ulchildlink"><strong><a href="26.0--qni-hosts-host_id-configs-GET">GET /qni/hosts/{host_id}/configs</a></strong><br>
Retrieves a list of QNI configurations. The list contains a single configuration.</li>
<li class="ulchildlink"><strong><a href="26.0--qni-hosts-host_id-configs-id-POST">POST /qni/hosts/{host_id}/configs/{id}</a></strong><br>
Updates the configuration of a QNI host. You cannot use this endpoint to update a host that is a part of a QNI stack. Use the QNI Stacking API instead.</li>
<li class="ulchildlink"><strong><a href="26.0--qni-stacking-stacks-GET">GET /qni/stacking/stacks</a></strong><br>
Retrieves a list of all QNI stacks in the system.</li>
<li class="ulchildlink"><strong><a href="26.0--qni-stacking-stacks-POST">POST /qni/stacking/stacks</a></strong><br>
Creates a QNI stack.</li>
<li class="ulchildlink"><strong><a href="26.0--qni-stacking-stacks-stack_id-DELETE">DELETE /qni/stacking/stacks/{stack_id}</a></strong><br>
Deletes a QNI stack, as specified by the stack ID.</li>
<li class="ulchildlink"><strong><a href="26.0--qni-stacking-stacks-stack_id-GET">GET /qni/stacking/stacks/{stack_id}</a></strong><br>
Retrieves a QNI stack, as specified by the stack ID.</li>
<li class="ulchildlink"><strong><a href="26.0--qni-stacking-stacks-stack_id-POST">POST /qni/stacking/stacks/{stack_id}</a></strong><br>
Updates a QNI stack, as specified by the stack ID.</li>
<li class="ulchildlink"><strong><a href="26.0--qni-stacking-standalone_hosts-GET">GET /qni/stacking/standalone_hosts</a></strong><br>
Retrieves a list of all standalone QNI hosts that can be added to a stack. (Not all QNI appliance types are stackable.)</li>
</ul>
</nav></aside></article>

