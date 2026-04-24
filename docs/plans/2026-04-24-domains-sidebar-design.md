# Domains Sidebar Design

**Feature:** Add a `Domains` section to the bookmark sidebar next to `Bundles` and `Tags`.

**Problem:** Users need a domain-oriented navigation entrypoint that works with favicon display, bookmark counts, and the existing custom domain normalization rules.

## Goals

- Show a new `Domains` section in the sidebar on bookmark list pages.
- Render each row as `favicon + domain + (bookmark count)`.
- Respect `custom_domain_root` rules when aggregating domains.
- Show configured roots hierarchically, with parent counts including the entire subtree.
- Keep unmatched hosts visible as their own flat top-level rows.
- Reuse the same logic on active, archived, shared, and trash pages.

## Confirmed Product Rules

- Without normalization rules, domains render flat by their actual host.
- With normalization rules, configured domains form a tree.
- Parent rows display the total bookmark count of the full subtree.
- Child rows display the count of their own subtree.
- Root groups are ordered by subtree bookmark count descending.
- Hosts that are not explicitly configured do not get their own child rows when they fall under a configured ancestor; they roll up into the nearest configured ancestor.
- Example with rules `docs.feishu.cn` and `feishu.cn`:
  - `docs.feishu.cn/123`
  - `feishu.cn/blog`
  - `131312.feishu.cn`
  - Sidebar:
    - `feishu.cn (3)`
    - `docs.feishu.cn (1)`

## UX

- The new section sits between `Bundles` and `Tags`.
- The section is collapsible like the existing sidebar sections.
- Rows are clickable and update the current bookmark query.
- Configured tree levels are rendered as a recursive tree and indented visually.
- Favicons are explicitly constrained to `16x16` so oversized site icons do not stretch rows.
- Selected domain filters are highlighted.
- Parent/root clicks apply a subtree filter (`exact host + descendants`).
- Flat unmatched hosts apply an exact-host filter only.
- Any node with children can expand/collapse its nested subtree.
- Each row uses a bundle-like two-column layout: content on the left, collapse control pinned to the right.
- Long domain names may wrap, but wrapped lines stay aligned with the first line's domain text after the favicon.

## Technical Design

### Domain tree construction

- Build a dedicated `DomainsContext` in `bookmarks/views/contexts.py`.
- Use the current page-specific bookmark queryset so counts stay aligned with:
  - current page type (`Bookmarks`, `Archived`, `Shared`, `Trash`)
  - current search/filter state
- Iterate matched bookmarks in Python using only the fields needed for the sidebar (`url`, `favicon_file`).
- Parse `custom_domain_root` into a normalized host list.
- For each bookmark host:
  - Find configured ancestors from broadest to most specific.
  - If ancestors exist, increment every node on that configured path.
  - If none exist, create/increment a flat top-level node for the exact host.
- Sort nodes at each level by subtree bookmark count descending, with host name as a stable tiebreaker.

### Favicon selection

- Prefer the favicon belonging to the node's exact host.
- If the node has no exact-host favicon, fall back to the first favicon found in its subtree.
- If neither exists, render the default static favicon.

### Query behavior

- Add a query helper that replaces existing `domain:(...)` field terms while preserving the rest of the search query.
- Domain sidebar rows will link to:
  - exact-host filters for flat rows
  - exact-host-plus-descendants filters for configured tree nodes

### Template structure

- Add a new sidebar partial: `bookmarks/templates/bookmarks/domain_section.html`.
- Add dedicated recursive partials for the tree nodes.
- Add a dedicated container id so Turbo partial updates can refresh only the domain tree content.
- Reuse the existing section header collapse pattern for the section itself.

### Styling

- Add domain list styles in `bookmarks/styles/bookmark-page.css`.
- Keep spacing and selection behavior visually consistent with `Bundles`.
- Add indentation via a CSS custom property based on depth.
- Constrain favicons with both HTML attributes and CSS sizing/object-fit.
- Remove native list markers on all domain tree levels.
- Match row spacing to the existing bundle list spacing.

### Interaction behavior

- Add a dedicated front-end behavior for the recursive domain tree.
- Use per-node expand/collapse state stored in `localStorage`.
- If a subtree contains the currently selected node, force that branch open on restore so the selection stays visible.

## Testing Strategy

- Utility/service tests for:
  - parsing configured roots
  - building hierarchical domain trees
  - computing exact vs subtree filter values
- View tests for:
  - flat rendering without normalization rules
  - hierarchical rendering with configured roots
  - selected domain highlighting / expected links
- Turbo update test to ensure the new sidebar container is refreshed.

## Risks

- Large bookmark sets make Python-side aggregation more expensive than a pure SQL aggregate.
- Query replacement must preserve existing free-text and tag search tokens.

## Chosen Trade-off

- Prefer a Python-side aggregation context first because it keeps the behavior explicit and easy to evolve.
- Avoid schema changes for this iteration.
