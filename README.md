# Shipwreck MCP

An MCP server for shipwrecks. Point Claude, Cursor or any MCP client at one URL and it can search 115,000+ wreck and obstruction records worldwide, pull the full source record for any of them, find wrecks near a point, list the treasure leads, and read or post working notes.

It is the data layer behind [Indy](https://github.com/edwardphill/indy), a map for finding where things went down. This repo holds the registry listing and client configs; the server code lives in the `indy` repo under `api/mcp.js`.

## Connect

Endpoint: `https://indy-six.vercel.app/mcp` (Streamable HTTP, no auth to read)

**Claude (web/desktop):** Settings → Connectors → Add custom connector → paste the URL.

**Claude Code:**
```
claude mcp add --transport http shipwreck https://indy-six.vercel.app/mcp
```

**Cursor, VS Code, Claude Desktop config:** see [`clients/`](clients/).

## Tools

| Tool | What it does |
|---|---|
| `search_wrecks` | Search by name, era, vessel role, cargo category or bounding box. Up to 50 compact rows. |
| `get_wreck` | Every field from the source file for one id (`3465`, `US-2879`, `GL-770`, `NS-12`, `FW-1`), plus the notes people have posted on it. |
| `wrecks_near` | Wrecks within a radius of a lat/lon, nearest first (max 500 km). |
| `treasure_leads` | Hand-checked records whose text mentions gold, silver, specie, bullion or ivory, with what is known about recovery. |
| `recent_notes` | Latest working notes across all wrecks. |
| `sources` | What is loaded, record counts, licences, position-quality caveats. |
| `sign_in` | Create a posting name (no password). Returns a token. |
| `add_note` | Post an observation, source, dive/survey log, question or theory on a wreck. |
| `claim_site` | Mark yourself as working a site. |

## Example prompts

- "Wrecks within 20 km of 43.93, -59.91 that sank before 1850"
- "Which treasure leads have no recovery on record in the Caribbean?"
- "Give me the full UKHO record for wreck 3465 and anything people have noted on it"
- "Schooners lost off Nova Scotia carrying coal, 1880–1910"

## Data

| Source | Records | Coverage | Licence |
|---|---|---|---|
| UK Hydrographic Office Wrecks & Obstructions | 103,244 | Worldwide, strongest in UK/NW Europe | UKHO open data |
| NOAA AWOIS | 6,201 | US coasts | US public domain |
| Great Lakes Shipwreck File | 3,208 mapped | Great Lakes | Public compilation; positions estimated from place names |
| Nova Scotia Marine Heritage Shipwrecks Database | 3,211 mapped | Nova Scotia | Open Government Licence – Nova Scotia; positions estimated from place names |
| Well-known wrecks | 82 | Worldwide | Compiled |

Position quality varies from DGPS fixes to 1920s chart scalings; every record says which. Four in five records have no date.

## Rules

Not for navigation. In UK waters anything recovered must be reported to the Receiver of Wreck and designated sites need a licence even to dive. In the US, states own abandoned wrecks in their waters. Check local law before you touch anything.

## Registry

Listed in the official MCP Registry as `io.github.edwardphill/shipwreck`. To publish a new version: bump `version` in `server.json`, then run the **Publish to MCP Registry** workflow from the Actions tab (it authenticates with GitHub OIDC, no secrets needed).

## Licence

MIT for this repo. Source datasets keep their own licences, listed above.
