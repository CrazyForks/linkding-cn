# Domains Sidebar Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Add a hierarchical `Domains` sidebar section with favicon, domain, and bookmark counts that respects custom domain normalization rules.

**Architecture:** Build a page-aware `DomainsContext` that aggregates the current bookmark queryset into a domain tree, render it through a dedicated sidebar partial, and wire links through query helpers that replace existing domain field terms while preserving other search tokens.

**Tech Stack:** Django views/templates, Python dataclasses/helpers, existing bookmark query pipeline, pytest-style Django test suite via `manage.py test`

---

### Task 1: Add the failing domain aggregation tests

**Files:**
- Modify: `bookmarks/tests/test_utils.py`
- Modify: `bookmarks/tests/test_bookmark_index_view.py`
- Modify: `bookmarks/tests/test_bookmark_action_view.py`
- Modify: `bookmarks/tests/helpers.py`

**Step 1: Write the failing tests**

- Add utility-level tests that define the expected tree for:
  - flat hosts with no rules
  - configured parent/child roots with rolled-up counts
- Add view tests that assert:
  - the `Domains` heading is rendered
  - rows contain the expected labels/counts
  - the hierarchy is reflected in the DOM
  - parent nodes render collapse controls
  - sibling child nodes are sorted by subtree count descending
- Add a Turbo update assertion for the new domain container.

**Step 2: Run tests to verify they fail**

Run: `python manage.py test bookmarks.tests.test_utils bookmarks.tests.test_bookmark_index_view bookmarks.tests.test_bookmark_action_view`

Expected: FAIL because `DomainsContext`, templates, and query helpers do not exist yet.

### Task 2: Implement domain normalization and tree building

**Files:**
- Modify: `bookmarks/utils.py`
- Modify: `bookmarks/queries.py`
- Modify: `bookmarks/views/contexts.py`
- Modify: `bookmarks/templatetags/shared.py`

**Step 1: Write minimal implementation**

- Add reusable helpers for:
  - configured domain root parsing
  - host extraction from URLs
  - canonical domain filter values
- Add a query helper that replaces `domain:(...)` tokens in `q`.
- Add `DomainsContext` and supporting item/tree classes in `bookmarks/views/contexts.py`.
- Update `extract_domain` to reuse the shared domain helper logic where appropriate.

**Step 2: Run targeted tests**

Run: `python manage.py test bookmarks.tests.test_utils`

Expected: PASS for the new aggregation helper coverage.

### Task 3: Render the sidebar section and hook it into all bookmark pages

**Files:**
- Add: `bookmarks/templates/bookmarks/domain_section.html`
- Add: `bookmarks/templates/bookmarks/domain_tree.html`
- Add: `bookmarks/templates/bookmarks/domain_tree_node.html`
- Modify: `bookmarks/templates/bookmarks/index.html`
- Modify: `bookmarks/templates/bookmarks/archive.html`
- Modify: `bookmarks/templates/bookmarks/shared.html`
- Modify: `bookmarks/templates/bookmarks/trash.html`
- Modify: `bookmarks/templates/bookmarks/updates/bookmark_view_stream.html`
- Modify: `bookmarks/views/bookmarks.py`
- Modify: `bookmarks/views/partials.py`
- Modify: `bookmarks/frontend/behaviors/bookmark-page.js`
- Modify: `bookmarks/styles/bookmark-page.css`

**Step 1: Write minimal implementation**

- Pass `domains` into page contexts and Turbo partial updates.
- Render the new section between `Bundles` and `Tags`.
- Replace the flat domain list with recursive tree partials.
- Add row markup, indentation, favicon fallback, explicit `16x16` favicon sizing, counts, and selected state.
- Sort nodes at each level by subtree bookmark count descending.
- Add per-node expand/collapse behavior for nodes with children.
- Use a bundle-like row layout with a right-side action column so the toggle stays pinned to the far right.
- Allow long domains to wrap inside the text column while keeping wrapped lines aligned after the favicon.
- Add a Turbo update target for the domains section.

**Step 2: Run targeted tests**

Run: `python manage.py test bookmarks.tests.test_bookmark_index_view bookmarks.tests.test_bookmark_action_view`

Expected: PASS for the new sidebar rendering and partial-update behavior.

### Task 4: Run the focused regression suite

**Files:**
- No code changes expected

**Step 1: Run verification**

Run: `python manage.py test bookmarks.tests.test_utils bookmarks.tests.test_bookmark_index_view bookmarks.tests.test_bookmark_shared_view bookmarks.tests.test_bookmark_archived_view bookmarks.tests.test_bookmark_action_view`

Expected: PASS

**Step 2: Review output**

- Confirm the new section works on active/shared/archived/trash views.
- Confirm counts and hierarchy match the approved rules.
