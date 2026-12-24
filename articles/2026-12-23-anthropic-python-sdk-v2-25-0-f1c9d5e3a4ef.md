---
title: "Anthropic Python SDK v2.25.0"
date: 2026-12-23
source: Anthropic Python SDK Releases
source_url: https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.25.0
---

# Anthropic Python SDK v2.25.0

Official SDK update with native resumption and timeout controls.

<h3>Features</h3>
<ul>
<li>
<p><strong>api:</strong> add schema_enforcement_failed to the beta stop_details types</p>
</li>
<li>
<p><strong>api:</strong> add support for Claude Tag Bundle credentials and domains</p>
</li>
<li>
<p><strong>api:</strong> add support for creating and renaming Claude Tag Bundles</p>
</li>
<li>
<p><strong>api:</strong> add support for resumption and server timeouts</p>
<p>Send the <code>resumption-2026-10-08</code> beta and enable <code>resumption</code> to continue a response that stopped at a limit. <code>server_timeout_minutes</code> sets how long the server works on a request. In the beta types, <code>stop_details</code> is now a union, so check its type before reading a refusal's fields.</p>
</li>
<li>
<p><strong>middleware:</strong> add BetaAutoResumeMiddleware</p>
</li>
<li>
<p><strong>streaming:</strong> handle incomplete blocks and replayed output</p>
<p>The <code>content_block</code> of the beta <code>content_block_stop</code> event can now also be a <code>BetaIncompleteContentBlock</code>, which it is when a block was cut off with <code>resumption</code> enabled.</p>
</li>
<li>
<p><strong>threads:</strong> resume a turn from its token</p>
</li>
</ul>
<h3>Bug Fixes</h3>
<ul>
<li><strong>client:</strong> always send raw requests from the cloud platform clients</li>
<li><strong>client:</strong> correct recent regressions in local file handling</li>
<li><strong>client:</strong> hide the methods that a cloud platform lacks from its client</li>
<li><strong>tools:</strong> continue a paused turn before a new tool runner sends tool changes or a compaction</li>
<li><strong>vertex:</strong> send raw requests for <code>/v1/</code> paths to the right URL</li>
</ul>
<h3>Chores</h3>
<ul>
<li><strong>docs:</strong> describe how analytics reports round date ranges</li>
</ul>
<h3>Documentation</h3>
<ul>
<li><strong>api:</strong> describe who can set Workspace safeguards_storage to none</li>
<li><strong>api:</strong> say when analytics reports withhold a former member's email address</li>
<li><strong>examples:</strong> use Claude Opus 5.6 and Sonnet 5.6</li>
</ul>

This story surfaced via Anthropic Python SDK Releases. For the original details and any numbers we have not confirmed here, follow the source below.

## Sources

- [Anthropic Python SDK Releases](https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.25.0)

