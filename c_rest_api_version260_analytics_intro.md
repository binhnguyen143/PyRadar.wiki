<!-- Source: https://github.com/binhnguyen143/qradar_api_26.0_docs/blob/master/c_rest_api_version260_analytics_intro.html -->

<article role="article" aria-labelledby="c_rest_api_version260_analytics_intro__title__1">
<h1 class="topictitle1" id="c_rest_api_version260_analytics_intro__title__1">analytics endpoints</h1>


<div class="body conbody"><p class="shortdesc">Use the references for REST API 26.0 analytics endpoints.</p>
<p></p>
</div>

<aside role="complementary" aria-labelledby="c_rest_api_version260_analytics_intro__title__1"><nav role="navigation">
<ul class="ullinks">
<li class="ulchildlink"><strong><a href="26.0--analytics-ade_rules-GET">GET /analytics/ade_rules</a></strong><br>
Retrieves a list of ADE rules.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-ade_rules-ade_rule_delete_tasks-task_id-GET">GET /analytics/ade_rules/ade_rule_delete_tasks/{task_id}</a></strong><br>
Retrieves the delete the ADE rule task status.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-ade_rules-ade_rule_dependent_tasks-task_id-GET">GET /analytics/ade_rules/ade_rule_dependent_tasks/{task_id}</a></strong><br>
Retrieves the dependent the ADE rule task status.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-ade_rules-ade_rule_dependent_tasks-task_id-POST">POST /analytics/ade_rules/ade_rule_dependent_tasks/{task_id}</a></strong><br>
Cancels a dependent the ADE rule task.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-ade_rules-ade_rule_dependent_tasks-task_id-results-GET">GET /analytics/ade_rules/ade_rule_dependent_tasks/{task_id}/results</a></strong><br>
Retrieves the ADE rule dependent task results.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-ade_rules-id-DELETE">DELETE /analytics/ade_rules/{id}</a></strong><br>
Deletes an ADE rule. To ensure safe deletion, a dependency check is carried out. The check might take some time. An asynchronous task is started to do this check.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-ade_rules-id-GET">GET /analytics/ade_rules/{id}</a></strong><br>
Retrieves an ADE rule.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-ade_rules-id-POST">POST /analytics/ade_rules/{id}</a></strong><br>
Updates the ADE rule owner or enabled/disabled only.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-ade_rules-id-dependents-GET">GET /analytics/ade_rules/{id}/dependents</a></strong><br>
Retrieves the objects that depend on the ADE rule.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-building_blocks-GET">GET /analytics/building_blocks</a></strong><br>
Retrieves a list of building block rules.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-building_blocks-building_block_delete_tasks-task_id-GET">GET /analytics/building_blocks/building_block_delete_tasks/{task_id}</a></strong><br>
Retrieves the delete the building block rule task status.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-building_blocks-building_block_dependent_tasks-task_id-GET">GET /analytics/building_blocks/building_block_dependent_tasks/{task_id}</a></strong><br>
Retrieves the dependent the building block rule task status.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-building_blocks-building_block_dependent_tasks-task_id-POST">POST /analytics/building_blocks/building_block_dependent_tasks/{task_id}</a></strong><br>
Cancels the dependent the building block rule task.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-building_blocks-building_block_dependent_tasks-task_id-results-GET">GET /analytics/building_blocks/building_block_dependent_tasks/{task_id}/results</a></strong><br>
Retrieves the building block rule dependent task results.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-building_blocks-id-DELETE">DELETE /analytics/building_blocks/{id}</a></strong><br>
Deletes the building block rule. To ensure safe deletion, a dependency check is carried out. This check might take some time. An asynchronous task to do is started for this check.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-building_blocks-id-GET">GET /analytics/building_blocks/{id}</a></strong><br>
Retrieves a building block rule.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-building_blocks-id-POST">POST /analytics/building_blocks/{id}</a></strong><br>
Updates the building block rule owner or enabled/disabled only.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-building_blocks-id-dependents-GET">GET /analytics/building_blocks/{id}/dependents</a></strong><br>
Retrieves the objects that depend on the building block rule.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-custom_actions-actions-GET">GET /analytics/custom_actions/actions</a></strong><br>
Retrieves a list of available custom actions.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-custom_actions-actions-POST">POST /analytics/custom_actions/actions</a></strong><br>
Creates a new custom action with the supplied fields.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-custom_actions-actions-action_id-DELETE">DELETE /analytics/custom_actions/actions/{action_id}</a></strong><br>
Deletes an existing custom action.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-custom_actions-actions-action_id-GET">GET /analytics/custom_actions/actions/{action_id}</a></strong><br>
Retrieves a custom action based on the supplied action_id.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-custom_actions-actions-action_id-POST">POST /analytics/custom_actions/actions/{action_id}</a></strong><br>
Updates an existing custom action.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-custom_actions-interpreters-GET">GET /analytics/custom_actions/interpreters</a></strong><br>
Retrieves a list of available custom action interpreters.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-custom_actions-interpreters-interpreter_id-GET">GET /analytics/custom_actions/interpreters/{interpreter_id}</a></strong><br>
Retrieves a custom action interpreter based on supplied interpreter_id.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-custom_actions-scripts-GET">GET /analytics/custom_actions/scripts</a></strong><br>
Retrieves a list of meta-data for available custom action script files.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-custom_actions-scripts-POST">POST /analytics/custom_actions/scripts</a></strong><br>
Creates a new custom action script file. Newly created custom action script files require a deployment before using.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-custom_actions-scripts-script_id-DELETE">DELETE /analytics/custom_actions/scripts/{script_id}</a></strong><br>
Deletes an existing custom action script file.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-custom_actions-scripts-script_id-GET">GET /analytics/custom_actions/scripts/{script_id}</a></strong><br>
Retrieves meta-data of a custom action script file based on supplied script_id.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-custom_actions-scripts-script_id-POST">POST /analytics/custom_actions/scripts/{script_id}</a></strong><br>
Updates an existing custom action script file. Updated custom action script files require a deployment before using.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-rule_groups-GET">GET /analytics/rule_groups</a></strong><br>
Retrieves a list of the rule groups.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-rule_groups-group_id-DELETE">DELETE /analytics/rule_groups/{group_id}</a></strong><br>
Deletes a rule. To ensure safe deletion, a dependency check is carried out. This check might take some time. An asynchronous task to do is started for this check.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-rule_groups-group_id-GET">GET /analytics/rule_groups/{group_id}</a></strong><br>
Retrieves a rule group.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-rule_groups-group_id-POST">POST /analytics/rule_groups/{group_id}</a></strong><br>
Updates the owner of a rule group.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-rules-GET">GET /analytics/rules</a></strong><br>
Retrieves a list of rules.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-rules-id-DELETE">DELETE /analytics/rules/{id}</a></strong><br>
Delete the rule. To ensure safe deletion, a dependency check is carried out. This check might take some time. An asynchronous task to do is started for this check.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-rules-id-GET">GET /analytics/rules/{id}</a></strong><br>
Retrieves a rule.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-rules-id-POST">POST /analytics/rules/{id}</a></strong><br>
Updates the rule owner or enabled/disabled only.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-rules-id-dependents-GET">GET /analytics/rules/{id}/dependents</a></strong><br>
Retrieves the objects that depend on the rule.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-rules-rule_delete_tasks-task_id-GET">GET /analytics/rules/rule_delete_tasks/{task_id}</a></strong><br>
Retrieves the delete the rule task status.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-rules-rule_dependent_tasks-task_id-GET">GET /analytics/rules/rule_dependent_tasks/{task_id}</a></strong><br>
Retrieves the dependent rule task status.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-rules-rule_dependent_tasks-task_id-POST">POST /analytics/rules/rule_dependent_tasks/{task_id}</a></strong><br>
Cancels the dependent the rule task.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-rules-rule_dependent_tasks-task_id-results-GET">GET /analytics/rules/rule_dependent_tasks/{task_id}/results</a></strong><br>
Retrieves the rule dependent task results.</li>
<li class="ulchildlink"><strong><a href="26.0--analytics-rules_offense_contributions-GET">GET /analytics/rules_offense_contributions</a></strong><br>
Retrieves Rule Offense contributions     Retieves Rule and Offense references in the system.</li>
</ul>
</nav></aside></article>

