# Notes

* [Sign-in session cookie must stay under 4096 bytes](/engineering/web/auth-session-cookie-size.md) - The web app's sign-in session cookie (wos-session, AuthKit's session) must stay under the browser's 4096-byte limit.
* [Route chunks and deploys](/engineering/web/chunk-loading.md) - Each route is its own chunk (adopt-react-router-v7).
* [Connector blurbs (BLURB_BY_SLUG)](/engineering/web/connector-blurbs.md) - BLURB_BY_SLUG in packages/frontend/app/connectors/utils/connectorDescription.ts holds one line per connector slug saying what agents do on that platform.
* [Connector catalog: categories, coming-soon rows and the /connectors fallback](/engineering/web/connector-catalog.md) - The connector catalog is the connectors table, seeded by migrations (see api-database-drizzle).
* [CSV exports](/engineering/web/csv-exports.md) - Table exports are generated server-side and streamed; the web app never builds a CSV in the browser.
* [Custom connector Add goes to hello@velowork.io](/engineering/web/custom-connector-add.md) - The Connectors catalog ends with a custom-connector box.
* [DataTable: select and facet filters live in the column header](/engineering/web/data-table-header-filters.md) - Since veloworkai/velo#291 (merged 2026-12-19), every DataTable puts its select and facet filters in the column header as a funnel icon, shown on hover and always while a filter is set (with the count of selected values).
* [Date parsing differs in Safari](/engineering/web/date-handling-safari.md) - Safari parses new Date('2026-10-09 10:00') (a space instead of T) as Invalid Date, while Chrome accepts it.
* [Design system](/engineering/web/design-system.md) - Needs filling: where components live, how tokens are defined, and the dark-mode chart colours decision (WEB-437).
* [Frontend: shared providers and hooks live in shared/hooks](/engineering/web/frontend-shared-hooks-location.md) - In packages/frontend, the app-wide providers and their hooks live under app/shared/hooks/, not as loose files in app/shared/.
* [Graph canvas zoom: crisp at rest, cheap per step](/engineering/web/graph-canvas-zoom.md) - The graph canvas (app/shared/components/graph) is shared by the agent builder, a run's graph and Memory, so a change to its zoom reaches all three.
* [Frontend tests always install their own matchMedia stub](/engineering/web/jsdom-matchmedia-test-setup.md) - The frontend test setup (packages/frontend/app/shared/testing/setup.ts) always replaces window.matchMedia with its own stub, which matches prefers-reduced-motion: reduce and no other query.
* [Memory page: Connect your agent guide (Memory MCP URL)](/engineering/web/memory-mcp-connect-guide.md) - Every Memory page that has a vault gets a "Connect your agent" button in the page bar (MemoryMcpGuide; not offered while there is no vault).
* [open-bot-avatar 0.5: imported materials, and destroy() blanks the canvas](/engineering/web/open-bot-avatar-0-5-gotchas.md) - Two behaviour changes in open-bot-avatar 0.5 (the bot avatars shown in the Runs list, the agent builder and the Look detail) bit the upgrade.
* [Messaging an agent run (veloworkai/velo#244)](/engineering/web/run-messages.md) - A person can write to an agent run from its run page.
* [Watch in Settings › Runs (not renamed Run Monitor)](/engineering/web/run-monitor.md) - Watch keeps its name on screen.
* [Runs page: how often it reads (polling, retries, grouped sections)](/engineering/web/runs-page-reads.md) - Since veloworkai/velo#283 the Runs page reads less.
* [Solar icon gotchas (close X size, hollow menu dots)](/engineering/web/solar-icon-gotchas.md) - The frontend's icons come from Solar (@solar-icons/react/linear).
* [Stuck runs (proposed, not adopted)](/engineering/web/stuck-runs.md) - A "stuck" run status was proposed in veloworkai/velo#243, which was closed without merging. #247 deliberately left out the "stuck" run status and its backend, so as of #247 it is not part of the app.
* [Text cut with an ellipsis shows a tooltip (TextWithTooltip)](/engineering/web/text-with-tooltip.md) - Text the frontend cuts with an ellipsis shows the whole text in a tooltip on hover, and only while it is cut.
