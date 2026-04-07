# Project Catalyst — Manager Guide

This guide covers everything available to users with the **Manager** role. Managers have all User capabilities plus a Team Dashboard to monitor their direct reports' activity and utilization.

---

## Everything Users Can Do

Managers have full access to all User features — deep research, account dossiers, guides, coaching, notes, and exports. See the [User Guide](user-guide.md) for details on those features.

---

## Navigation

Managers see an additional section in the sidebar:

- **Team** — your team utilization dashboard

---

## Team Dashboard

The Team Dashboard gives you a graphical view of how your direct reports are using Project Catalyst.

### KPI Cards

Five cards across the top:
- **Team Size** — active users out of total assigned to you
- **Research Runs** — total deep research started by your team
- **Discovery Guides** — discovery guides generated
- **Demo Guides** — demo guides generated
- **Coaching Sessions** — coaching analyses run on transcripts

### Period Toggle

Switch between **7 days** and **30 days** in the top right. All charts, cards, and stats update to reflect the selected period.

### Activity by Team Member Chart

A stacked bar chart showing each team member's activity breakdown:
- **Blue** — Research runs
- **Purple** — Guides created
- **Amber** — Coaching sessions

Members are sorted by total activity (most active on the left). This is the fastest way to spot who's engaged and who might need a nudge.

### Activity Mix Chart

A donut chart showing the overall breakdown of your team's activity across research, discovery guides, demo guides, and coaching. Helps you see if the team is balanced across the sales cycle or clustering in one area.

### Team Member Cards

Each team member gets a card showing:
- **Avatar, name, email, and role badge**
- **4 mini stat bars** — Research, Discovery, Demo, Coaching — with visual progress indicators
- **Last active** — how recently they used the platform
- **Total actions** count for the period

#### Expanding Activity Detail

Click any team member card to expand it and see their **Recent Activity** feed:
- Timestamped entries showing what they did and which account
- Color-coded dots by action type (blue = research, purple = guides, amber = coaching)

Click again to collapse.

---

## What Gets Tracked

The following actions are automatically logged when your team members perform them:

| Action | Triggered When |
|--------|---------------|
| `research_started` | User starts deep research on a company |
| `guide_created_discovery` | User generates a discovery guide |
| `guide_created_demonstrations` | User generates a demo guide |
| `coaching_requested_discovery` | User runs coaching on a discovery transcript |
| `coaching_requested_demonstrations` | User runs coaching on a demo transcript |
| `account_viewed` | User opens an account detail page |

---

## Who You See

- **Managers** see only their direct reports (users assigned to them by an admin)
- If no users are assigned to you, you'll see a message directing you to ask an admin

To get users assigned to your team, contact your admin — they can set the manager on each user's profile in the User Management panel.

---

## Tips

- **Check the 7-day view weekly** — spot trends before they become problems
- **Use the bar chart** to identify reps who aren't creating guides or getting coaching — they may need help with the workflow
- **Click into individual cards** to see exactly which accounts a rep is working on
- **Compare 7d vs 30d** — a rep who was active 30d ago but quiet this week might be stuck
- **Lead by example** — your own activity shows up to any admin watching the dashboard
