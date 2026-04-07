# Project Catalyst — Admin Guide

This guide covers everything available to users with the **Admin** role. Admins have all User and Manager capabilities plus full user management, system visibility, and configuration access.

---

## Everything Managers Can Do

Admins have full access to all User and Manager features — deep research, account dossiers, guides, coaching, notes, exports, and the Team Dashboard. See the [User Guide](user-guide.md) and [Manager Guide](manager-guide.md) for details.

**Key difference on the Team Dashboard:** Admins see **all users** in the system, not just direct reports.

---

## Navigation

Admins see two additional items in the sidebar:

- **Team** — team utilization dashboard (sees all users)
- **User Management** — create, edit, and manage user accounts

---

## User Management

The User Management panel is your control center for all user accounts in the system.

### Viewing Users

Users are listed alphabetically by first name in a table showing:
- **Name**
- **Email**
- **Role** — dropdown to change (user / manager / admin)
- **Manager** — dropdown to assign a manager
- **Status** — active or disabled
- **Actions** — password reset and delete

### Creating Users

1. Click **Add User** in the top right
2. Fill in the form:
   - **Name** — full name
   - **Email** — must be unique across the system
   - **Password** — temporary password (user will be forced to change it on first login)
   - **Role** — User, Manager, or Admin
   - **Manager** — optionally assign to a manager (dropdown shows all managers and admins)
3. Click **Create User**

The new user will:
- Be created with `must_reset_password: true`
- Be forced to set a new password on their first login
- Immediately appear in their manager's Team Dashboard

### Roles

| Role | Capabilities |
|------|-------------|
| **User** | Deep research, accounts, guides, coaching, notes, exports |
| **Manager** | Everything users can do + Team Dashboard showing their direct reports |
| **Admin** | Everything + User Management + Team Dashboard showing all users |

#### Changing Roles

Click the role dropdown on any user's row to change it. Changes take effect immediately.

- Promoting a user to **manager** makes them visible in the Manager dropdown for other users
- Promoting to **admin** gives them access to User Management
- You cannot change your own role (safety measure)

### Assigning Managers

Click the **Manager** dropdown on any user's row to assign or change their manager. Options show all users with the manager or admin role.

- Set to "None" to unassign
- A user's manager determines who sees them in the Team Dashboard
- Managers can only see their own direct reports; admins see everyone

### Enabling/Disabling Users

Click the **Active/Disabled** badge to toggle. Disabled users:
- Cannot log in
- Still appear in the user list and Team Dashboard (grayed out)
- Can be re-enabled at any time

You cannot disable yourself.

### Resetting Passwords

Click the **key icon** on any user's row:
1. Enter the new temporary password
2. Click **Save**
3. The user's `must_reset_password` flag is set to `true`
4. On their next login, they'll be forced to set a new password

This works for any user including yourself.

### Deleting Users

Click the **trash icon** on any user's row. You'll be asked to confirm.

- Deletes the user account permanently
- You cannot delete yourself
- Activity logs from the deleted user remain in the system

---

## Team Dashboard (Admin View)

The Team Dashboard works the same as for managers, with one key difference:

- **Admins see all users** in the system (except themselves), regardless of manager assignment
- This gives you a bird's-eye view of platform adoption across the entire organization

Use this to:
- Monitor overall adoption and utilization
- Identify power users and users who need training
- Track team activity trends over 7 or 30 day windows

---

## System Configuration

### Environment Variables

These are configured in the backend `.env` file:

| Variable | Description |
|----------|-------------|
| `CLAUDE_API_KEY` | ServiceNow proxy API key |
| `CLAUDE_SESSION_COOKIE` | ServiceNow proxy session cookie |
| `CLAUDE_MODEL` | Claude model (default: `claude-opus-4-6`) |
| `CLAUDE_WEB_SEARCH` | Enable web search in API calls (default: `false` — not supported by proxy) |
| `JWT_SECRET` | Secret key for JWT token signing |
| `JWT_EXPIRY_HOURS` | Token lifetime (default: 24 hours) |
| `CACHE_TTL_SECONDS` | Redis cache TTL for research results (default: 604800 = 7 days) |
| `DATABASE_URL` | PostgreSQL connection string |
| `REDIS_URL` | Redis connection string |

### API Credentials

The Claude API is accessed through a ServiceNow proxy. If you get 403 errors:
1. Check that `CLAUDE_API_KEY` and `CLAUDE_SESSION_COOKIE` are current
2. These credentials may expire — update them in `.env` and restart the backend

### Backend Management

```bash
# Restart backend (picks up .env changes)
kill $(pgrep -f "uvicorn app.main") && \
nohup python3 -m uvicorn app.main:app --host 0.0.0.0 --port 8002 --reload > /tmp/catalyst-backend.log 2>&1 &

# Run database migrations
cd backend && python3 -m alembic upgrade head

# Rebuild frontend
cd frontend && npm run build
```

### MCP Server

Project Catalyst includes an MCP server for Claude.ai integration:

```bash
# Start MCP server (port 8003, proxied through nginx)
cd /opt/project_catalyst/project_catalyst
python3 mcp_server.py
```

SSE endpoint: `https://<host>/project_catalyst/mcp/sse`

The MCP server exposes 17 tools including login, research, accounts, guides, coaching, team management, and user administration. Requires a valid SSL certificate for Claude.ai to connect.

---

## Audit Logs

Research runs generate detailed audit logs in `/audit_log/`:

- Filename format: `YYYY-MM-DD-{company}-{run-id}-deepresearch.json`
- Contains timing, token usage, errors, and full pipeline stage details
- Each stage (scrape, analyze, embed, etc.) is individually timed
- Useful for debugging failed research runs

---

## Data Management

### Account Deletion

Deleting an account removes:
- The account record
- All research runs and dossier data
- All embeddings
- All notes (discovery, demo, general)
- All activity log entries for that account

**Not removed:** Files on disk (guides, transcripts, overviews in `/accounts/` directory)

### File System Structure

```
/accounts/{company-name}/
  overview/           -- exported dossier .md files
  discovery/          -- discovery guide .md files
    transcripts/      -- discovery call transcripts + .coaching.json
  demonstrations/     -- demo guide .md files
    transcripts/      -- demo call transcripts + .coaching.json
/audit_log/           -- per-run JSON audit logs
```

---

## Tips

- **Set up managers first** — create manager accounts, then assign users to them so the Team Dashboard is useful from day one
- **Use temporary passwords** — always set simple temps and let the forced reset handle security
- **Monitor the 30-day view** — gives you the best picture of sustained adoption vs. one-time usage
- **Check audit logs for failures** — if a user reports research failing, the audit log has the full error trace
- **Keep API credentials fresh** — ServiceNow proxy credentials may expire; watch for 403 errors in the backend log
