--- 
title: agent_session_repositories
hide_title: false
hide_table_of_contents: false
keywords:
  - agent_session_repositories
  - system
  - jira
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the agent_session_repositories resource in the jira system service using SQL"
custom_edit_url: null
image: /img/stackql-jira-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>agent_session_repositories</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="agent_session_repositories" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="jira.system.agent_session_repositories" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' }
    ]}
>
<TabItem value="get">

Returned if the request is successful.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><CopyableCode code="conversation_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Canonical conversation ID. (wire: conversationId)</td>
</tr>
<tr>
    <td><CopyableCode code="issue_id" /></td>
    <td><code>string</code></td>
    <td>Numeric work item ID. (example: 10001) (wire: issueId)</td>
</tr>
<tr>
    <td><CopyableCode code="agent" /></td>
    <td><code>object</code></td>
    <td>The agent running the session.</td>
</tr>
<tr>
    <td><CopyableCode code="conversation_snapshot" /></td>
    <td><code>string</code></td>
    <td>AVAILABLE: the authorized conversation and a complete visible message page were read for the current repository action. NOT\_AVAILABLE: that history could not be projected; no repository lookup ran. (AVAILABLE, NOT_AVAILABLE) (wire: conversationSnapshot)</td>
</tr>
<tr>
    <td><CopyableCode code="issue_key" /></td>
    <td><code>string</code></td>
    <td>Work item key. (example: PROJ-123) (wire: issueKey)</td>
</tr>
<tr>
    <td><CopyableCode code="pending_interaction" /></td>
    <td><code>object</code></td>
    <td>A current outstanding question. Identifiers come from the runtime; a write must recheck them before answering. (wire: pendingInteraction)</td>
</tr>
<tr>
    <td><CopyableCode code="repository_search" /></td>
    <td><code>object</code></td>
    <td>Outcome of a repository suggestions or name-search lookup on the dedicated repositories resource. Verified matches are returned in pendingInteraction.repositories. A search never selects a repository. (wire: repositorySearch)</td>
</tr>
<tr>
    <td><CopyableCode code="repository_selection" /></td>
    <td><code>object</code></td>
    <td>Validation of selectedRepositoryId against the current repository question, site and caller. Answer only when the status is ACCEPTED and the identifiers still match the question being answered. (wire: repositorySelection)</td>
</tr>
<tr>
    <td><CopyableCode code="state" /></td>
    <td><code>string</code></td>
    <td>Current conversation state, for example INPUT\_REQUIRED.</td>
</tr>
<tr>
    <td><CopyableCode code="state_source" /></td>
    <td><code>string</code></td>
    <td>CONVERSATION: state came from the current authorized conversation read. ASSOCIATION: no current conversation state was available, so public association state is shown. (CONVERSATION, ASSOCIATION) (wire: stateSource)</td>
</tr>
</tbody>
</table>
</TabItem>
</Tabs>

## Methods

The following methods are available for this resource:

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Accessible by</th>
    <th>Required Params</th>
    <th>Optional Params</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><a href="#get"><CopyableCode code="get" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-issue_id_or_key"><code>issue_id_or_key</code></a>, <a href="#parameter-conversation_id"><code>conversation_id</code></a>, <a href="#parameter-cloud_id"><code>cloud_id</code></a></td>
    <td><a href="#parameter-repository_search"><code>repository_search</code></a>, <a href="#parameter-selected_repository_id"><code>selected_repository_id</code></a></td>
    <td>Returns verified repository choices or selection validation for the current repository question on one agent session. Use the conversation ID returned when the session was started or listed. Every read checks access to the work item, that the session is associated with this work item, that the agent is supported, that you started it, and that a supported repository action is currently pending.&lt;br /&gt;&lt;br /&gt;**&#91;Permissions&#93;(#permissions) required:**&lt;br /&gt;&lt;br /&gt; *  Browse &#91;project permission&#93;(https:​//support.atlassian.com/jira-cloud-administration/docs/manage-project-permissions/) in the project that contains the work item.&lt;br /&gt; *  If &#91;issue-level security&#93;(https:​//confluence.atlassian.com/x/J4lKLg) is configured, issue-level security permission to view the work item.&lt;br /&gt; *  You started the agent session.&lt;br /&gt;&lt;br /&gt;With no query parameters, Jira resolves verified repositories suggested by the current action and preserves their order. It does not enumerate the site catalog. Pass `repositorySearch` to find connected repositories by name among those the question accepts and that you can currently read. Before answering, pass the chosen stable ID as `selectedRepositoryId` together with its canonical name as `repositorySearch`.</td>
</tr>
</tbody>
</table>

## Parameters

Parameters can be passed in the `WHERE` clause of a query. Check the [Methods](#methods) section to see which parameters are required or optional for each operation.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr id="parameter-cloud_id">
    <td><CopyableCode code="cloud_id" /></td>
    <td><code>string</code></td>
    <td>The cloud ID of the Jira Cloud site. Resolved from ATLASSIAN_CLOUD_ID when set; SELECT cloud_id FROM jira.atlassian_tenant.info WHERE site = '&lt;site&gt;' answers it. (x-stackQL-envVar: ATLASSIAN_CLOUD_ID)</td>
</tr>
<tr id="parameter-conversation_id">
    <td><CopyableCode code="conversation_id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-issue_id_or_key">
    <td><CopyableCode code="issue_id_or_key" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-repository_search">
    <td><CopyableCode code="repository_search" /></td>
    <td><code>string</code></td>
    <td>a repository name, such as `octo-org/payments-api`, to find among the connected repositories you can read. At most 200 characters. (wire: repositorySearch)</td>
</tr>
<tr id="parameter-selected_repository_id">
    <td><CopyableCode code="selected_repository_id" /></td>
    <td><code>string</code></td>
    <td>the stable ID of a repository returned by a search, to validate before answering. Requires `repositorySearch` with the selected repository's name as a lookup hint. (wire: selectedRepositoryId)</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' }
    ]}
>
<TabItem value="get">

Returns verified repository choices or selection validation for the current repository question on one agent session. Use the conversation ID returned when the session was started or listed. Every read checks access to the work item, that the session is associated with this work item, that the agent is supported, that you started it, and that a supported repository action is currently pending.&lt;br /&gt;&lt;br /&gt;**&#91;Permissions&#93;(#permissions) required:**&lt;br /&gt;&lt;br /&gt; *  Browse &#91;project permission&#93;(https:​//support.atlassian.com/jira-cloud-administration/docs/manage-project-permissions/) in the project that contains the work item.&lt;br /&gt; *  If &#91;issue-level security&#93;(https:​//confluence.atlassian.com/x/J4lKLg) is configured, issue-level security permission to view the work item.&lt;br /&gt; *  You started the agent session.&lt;br /&gt;&lt;br /&gt;With no query parameters, Jira resolves verified repositories suggested by the current action and preserves their order. It does not enumerate the site catalog. Pass `repositorySearch` to find connected repositories by name among those the question accepts and that you can currently read. Before answering, pass the chosen stable ID as `selectedRepositoryId` together with its canonical name as `repositorySearch`.

```sql
SELECT
conversation_id,
issue_id,
agent,
conversation_snapshot,
issue_key,
pending_interaction,
repository_search,
repository_selection,
state,
state_source
FROM jira.system.agent_session_repositories
WHERE issue_id_or_key = '{{ issue_id_or_key }}' -- required
AND conversation_id = '{{ conversation_id }}' -- required
AND cloud_id = '{{ cloud_id }}' -- required unless ATLASSIAN_CLOUD_ID is set
AND repository_search = '{{ repository_search }}'
AND selected_repository_id = '{{ selected_repository_id }}'
;
```
</TabItem>
</Tabs>
