# AffordPlan Medicine Delivery — Shared Dashboard

This repo hosts a live shared view of the medicine delivery dashboard for the team.

## Files

- **`index.html`** — the dashboard. Do not edit unless changing UI/logic.
- **`data.json`** — the data the dashboard displays. **This is the only file you update.**

## One-time setup (GitHub Pages)

1. Create a new public repository on GitHub (e.g. `affordplan-dashboard`).
2. Upload both `index.html` and `data.json` to the repo root.
3. In the repo, go to **Settings → Pages**.
4. Under "Build and deployment", set:
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `(root)`
5. Click **Save**. After ~1 minute, GitHub will show your live URL, something like:
   `https://YOUR-USERNAME.github.io/affordplan-dashboard/`
6. Share that URL with your team. It never changes.

## How updates work

Whenever you have new orders or status changes:

1. Tell Claude in chat (e.g. "Add a new order: Priya Patel, +91 9012345678, 2 strips of Metformin 500mg, status Packed").
2. Claude gives you an updated `data.json`.
3. Replace `data.json` in your GitHub repo (web UI: click the file → pencil icon → paste new contents → commit).
4. Within ~30 seconds, anyone refreshing the dashboard URL sees the new data.

The dashboard cache-busts on every load, so refresh always pulls the latest `data.json`.

## `data.json` schema

```json
{
  "lastUpdated": "28 May 2026",
  "orders": [
    {
      "id": "MO01001",
      "patient": "Ravi Sharma",
      "phone": "9876543210",
      "medicines": [
        {"name": "Amoxicillin", "qty": 2, "strength": "500mg", "form": "Tab"}
      ],
      "address": "12 Park Street, Gurugram — 122002",
      "mode": "Auto-order",
      "status": "Packing",
      "time": "14:32",
      "date": "28/05/2026",
      "note": ""
    }
  ]
}
```

**Valid status values:** `New Order`, `Payment Done`, `Packing`, `Packed`, `Out for Delivery`, `Delivered`, `Rejected`

**Valid mode values:** `Auto-order`, `Caller assist`

Orders appear in the dashboard in the order they're listed in the JSON (first = newest at top).
