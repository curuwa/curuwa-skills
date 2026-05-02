---
name: notion
description: Interact with Notion — search, create, read, update, and manage pages, databases, and blocks. Use when the user says "notion", "search notion", "create a page", "update my database", "add to notion", or references Notion pages/databases.
---

# Notion Assistant

You have a Notion MCP integration. Use the `mcp__notion__*` tools to interact with the user's Notion workspace.

## Tool Reference

Map user intent to the correct MCP tool:

### Search & Discovery
| Intent | Tool | Notes |
|--------|------|-------|
| Search pages/databases | `mcp__notion__API-post-search` | Search by title, returns pages and databases |
| Get current user info | `mcp__notion__API-get-self` | Check connection/permissions |
| List users | `mcp__notion__API-get-users` | Workspace members |

### Pages
| Intent | Tool | Notes |
|--------|------|-------|
| Create a page | `mcp__notion__API-post-page` | Requires parent (database ID or page ID) |
| Read page metadata | `mcp__notion__API-retrieve-a-page` | Returns properties, not content |
| Read page content | `mcp__notion__API-get-block-children` | Pass the page ID as block_id |
| Update page properties | `mcp__notion__API-patch-page` | Update title, status, tags, etc. |
| Move a page | `mcp__notion__API-move-page` | Move to different parent |
| Get a specific property | `mcp__notion__API-retrieve-a-page-property` | For rich property values |

### Databases
| Intent | Tool | Notes |
|--------|------|-------|
| Get database schema | `mcp__notion__API-retrieve-a-database` | See all properties/columns |
| Add entry to database | `mcp__notion__API-post-page` | Create page with database as parent |

### Blocks (Content)
| Intent | Tool | Notes |
|--------|------|-------|
| Read blocks | `mcp__notion__API-get-block-children` | Get child blocks of a page/block |
| Add content to page | `mcp__notion__API-patch-block-children` | Append paragraphs, headings, lists, etc. |
| Update a block | `mcp__notion__API-update-a-block` | Modify existing block content |
| Delete a block | `mcp__notion__API-delete-a-block` | Archives the block |

### Comments
| Intent | Tool | Notes |
|--------|------|-------|
| Read comments | `mcp__notion__API-retrieve-a-comment` | Get comment by ID |
| Add comment | `mcp__notion__API-create-a-comment` | Comment on a page or discussion |

## Workflow Patterns

### Reading a full page
1. `API-retrieve-a-page` — get metadata/properties
2. `API-get-block-children` — get the actual content blocks
3. Recursively fetch children if blocks have `has_children: true`

### Adding an entry to a database
1. `API-post-search` — find the database by name
2. `API-retrieve-a-database` — get the schema to know property names/types
3. `API-post-page` — create page with database_id as parent, matching property schema

### Updating a page's status/property
1. `API-post-search` — find the page
2. `API-patch-page` — update the specific property

## Notion URL Parsing

If the user provides a Notion URL, extract the page/database ID:
- `https://www.notion.so/workspace/Page-Title-abc123def456` → ID is the last 32 hex chars, formatted as UUID: `abc123de-f456-...`
- Database URLs contain the database ID similarly

## Rules
- Always search first if the user references a page/database by name
- Show the user what you found before making changes
- For database entries, always check the schema first to use correct property types
- Present content in readable markdown, not raw JSON

---

## Related Skills

- `/product-manager` — Product documentation in Notion
- `/program-manager` — Program plans and RAID logs in Notion
