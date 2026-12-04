# PartsPlan for Claude Code and Cursor

Datasheet evidence for firmware, PCB design and circuit review.

PartsPlan connects your agent to an archive of manufacturer datasheets for electronic components and takes it to the page that answers the question: the exact document, page, table or figure, read from the original.

## What's in this plugin

- `.mcp.json` (Claude Code) and `mcp.json` (Cursor) — the PartsPlan MCP server `https://worker.partsplanai.com/mcp` (remote; you sign in with your PartsPlan account, no API key in the config)
- `skills/partsplan-datasheets/SKILL.md` — how the agent uses the tools and cites pages
- `skills/circuit-review/` — reviews a finished schematic, BOM or PCB layout and points out problems with the datasheet document and page behind each one; it does not validate or redesign the circuit
- `skills/datasheet-folder/SKILL.md` — fills a design project's datasheet folder with the manufacturer datasheet PDFs for its BOM (KiCad, EasyEDA/JLCPCB, Altium and other project layouts), so tools that read local PDFs can use them; it only places files
- `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` — the Claude Code plugin manifest and marketplace entry
- `.cursor-plugin/plugin.json` — the Cursor plugin manifest

Nothing runs on your machine: the plugin has no local code, scripts or hooks.

This repository holds only the plugin configuration and the skills. The PartsPlan service runs at [partsplanai.com](https://partsplanai.com/en) under its own [terms](https://partsplanai.com/en/terms).

## Install

- **Claude Code** (2.1.275 or later): `/plugin install partsplan --marketplace bboinzg-dev/partsplan-plugin`
  Older versions: `/plugin marketplace add bboinzg-dev/partsplan-plugin`, then `/plugin install partsplan@partsplan`.
- **Claude (web, desktop, mobile):** add PartsPlan from the connector directory — [claude.ai/directory/partsplan](https://claude.ai/directory/partsplan)
- **ChatGPT:** open the PartsPlan app — [chatgpt.com/plugins/plugin_asdk_app_6ac76b2dd1388191814e6d64da879049](https://chatgpt.com/plugins/plugin_asdk_app_6ac76b2dd1388191814e6d64da879049)
- **Cursor Marketplace:** search for "PartsPlan" (the listing is in review as of November 2026; until it appears, use the manual setup below).
- **Manual (Cursor):** add the server to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "partsplan": { "url": "https://worker.partsplanai.com/mcp" }
  }
}
```

- **Cline:** open **Customize → MCP → Add Remote Server** (older versions: **MCP Servers → Remote Servers**), enter Server Name `partsplan`, Server URL `https://worker.partsplanai.com/mcp` and Transport Type **Streamable HTTP**, click **Add Server**, then click **Authenticate** and sign in in the browser. If the sign-in takes longer than a minute, Cline may stop with "timed out after 60s"; click **Authenticate** again. Or add it to the MCP settings JSON (**Edit Configuration** in the same tab; the file is `~/.cline/data/settings/cline_mcp_settings.json` for both the VS Code extension and the Cline CLI). `timeout` (seconds) is Cline's MCP request time limit (60 by default):

```json
{
  "mcpServers": {
    "partsplan": {
      "type": "streamableHttp",
      "url": "https://worker.partsplanai.com/mcp",
      "timeout": 300,
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

  Keep `"type": "streamableHttp"`: without it Cline uses the legacy SSE transport.

The first tool call opens the PartsPlan sign-in page (Google or email). A free plan is available — see [pricing](https://partsplanai.com/en/pricing). Setup for other apps: [partsplanai.com/en/developers](https://partsplanai.com/en/developers).

## Try

- "Using PartsPlan, find the Config register table in the ADS1115 datasheet and write the bit fields as C defines, citing the page."
- "Using PartsPlan, where does the TPS7A4701 datasheet give the dropout voltage at 1 A? Show the table row and page."
- "Using PartsPlan, check this BOM against the manufacturer datasheets: TPS7A4701RGWR, TPS62130RGTR, ADS1148IPWR (Texas Instruments)."
- "Using PartsPlan, put the datasheets for this project's BOM into its datasheets folder."

## Tools

| Tool | What it does |
|---|---|
| `check_bom` | Up to 100 BOM or schematic lines in one call: whether that manufacturer's datasheet is in the archive and whether its pages can be read |
| `find_datasheet` | The manufacturer's document for a part number |
| `get_datasheet_map` | Where sections, tables and figures are in a document |
| `search_datasheet` | Pages, excerpts or every matching line for given terms |
| `get_page_blocks` | Page text with source labels |
| `get_page_image` | The original page or a crop of it |
| `get_figure_data` | Graph values with the figure's page, only when they can be read with certainty |
| `reference_circuits` | Application-circuit pages in the manufacturer's datasheet |
| `search_parts` | Candidate parts by description, device type, values or maker |
| `compare_points` | An adjustable comparison rubric with the datasheet pages to read — no scores or verdicts |
| `check_stock` | Live distributor stock, price breaks and lead time for up to three exact part numbers, on request — shown as each distributor reports it, not stored, no currency conversion |
| `request_datasheet_collection` | Records a request to collect a missing datasheet |
| `report_problem` | Records a report when an answer did not match the original |
| `request_quote` | Sends your sourcing inquiry (1–50 part lines with quantities) to Dabit, the component supplier that operates PartsPlan — only when you ask for a quote. Dabit replies by email |

### Tools that send or record something

Most tools only read the datasheet archive. Four do more, and each runs only when you ask for it:

- **`request_quote` sends a message.** It sends the part lines, quantities and any note you give to Dabit as a sourcing inquiry, and Dabit replies by email. It does not place an order, take a payment or commit you to anything.
- **`request_datasheet_collection` records a request.** It adds the part number you name to PartsPlan's collection queue.
- **`report_problem` records a report.** It stores your description of an answer that did not match the original datasheet.
- **`check_stock` sends part numbers out.** It sends the part numbers you ask about to distributor APIs to fetch current values.

No tool in this plugin deletes anything, publishes anything, makes a payment, or changes access or permissions — on your machine, in your repository or in your PartsPlan account.

## Data handling

- **Sent to PartsPlan:** only what the agent puts into a tool call — part numbers, manufacturer names, BOM lines, search terms, document and page identifiers — together with your PartsPlan sign-in.
- **Stock and price requests:** `check_stock` sends the part numbers you ask about to distributor APIs to fetch current values; PartsPlan does not store the results.
- **Quote inquiries:** `request_quote` sends the part lines and quantities in your inquiry to Dabit, which keeps them to answer you by email.
- **Not sent by the plugin:** your project files. If the agent reads a BOM file in your repository, it sends the lines it extracted, not the file.
- **Saved on your machine:** only the datasheet PDFs the agent downloads when you ask it to fill a project's datasheet folder.
- **Kept by PartsPlan:** request records (tool, time, result) and how they are processed, as described in the [privacy policy](https://partsplanai.com/en/privacy).

## Limits

- Answers point to the document and page they were read from; missing information is not estimated.
- An empty result covers the PartsPlan archive only — the manufacturer's site may still have the document.
- A datasheet PDF download counts as 10 calls toward the account's limits. An archived copy may not be the manufacturer's current edition.
- Stock and prices come only from `check_stock`, on request, as each distributor reports them (not stored, no currency conversion). No circuit validation.

## Links

[Website](https://partsplanai.com/en) · [Privacy](https://partsplanai.com/en/privacy) · [Terms](https://partsplanai.com/en/terms) · Support: hello@partsplanai.com

## License

The files in this repository are released under the [MIT License](LICENSE).
