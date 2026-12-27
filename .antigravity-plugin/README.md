# PartsPlan

Datasheet evidence for firmware, PCB design and circuit review.

PartsPlan connects Antigravity to an archive of manufacturer datasheets for electronic components. The agent finds the document for a part, opens the page that prints the answer (a register map, pinout, electrical table, graph or application circuit) and cites the document and page.

## Before you install

- A PartsPlan account (Google or email sign-in). A free plan is available, see [pricing](https://partsplanai.com/en/pricing).
- Nothing runs on your machine: the MCP server is remote, and the plugin has no local code, scripts or hooks.

## Set up

1. Install the plugin.
2. When Antigravity asks for authentication, or from the MCP server list, choose **Authenticate**. The PartsPlan sign-in page opens in your browser.
3. Sign in, allow the connection, paste the code you receive into Antigravity if it asks for one, and submit it.

Step-by-step help: [partsplanai.com/en/developers](https://partsplanai.com/en/developers#antigravity)

## Example workflows

- **One value with its page:** "Where does the TPS7A4701 datasheet give the dropout voltage at 1 A? Show the table row and page."
- **Firmware from a register table:** "Find the Config register table in the ADS1115 datasheet and write the bit fields as C defines, citing the page."
- **A whole BOM:** "Check this BOM against the manufacturer datasheets: TPS7A4701RGWR, TPS62130RGTR, ADS1148IPWR (Texas Instruments)."
- **Datasheets into the project:** "Put the datasheets for this project's BOM into its datasheets folder."

## Skills

- `partsplan-datasheets`: how the agent uses the tools and cites pages
- `circuit-review`: reviews a finished schematic, BOM or PCB layout and points out problems with the datasheet document and page behind each one; it does not validate or redesign the circuit
- `datasheet-folder`: fills a design project's datasheet folder with the manufacturer datasheet PDFs for its BOM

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
| `compare_points` | An adjustable comparison rubric with the datasheet pages to read, without scores or verdicts |
| `check_stock` | Live distributor stock, price breaks and lead time for up to three exact part numbers, on request |
| `request_datasheet_collection` | Records a request to collect a missing datasheet |
| `report_problem` | Records a report when an answer did not match the original |
| `request_quote` | Sends your sourcing inquiry to Dabit, the component supplier that operates PartsPlan, only when you ask for a quote. Dabit replies by email |

Most tools only read the datasheet archive. The last three and `check_stock` send or record something, and each runs only when you ask for it. No tool deletes or publishes anything, makes a payment, or changes access or permissions.

## Data handling

- **Sent to PartsPlan:** only what the agent puts into a tool call (part numbers, manufacturer names, BOM lines, search terms, document and page identifiers) together with your PartsPlan sign-in.
- **Not sent by the plugin:** your project files. If the agent reads a BOM file, it sends the lines it extracted, not the file.
- **Stock and price requests:** `check_stock` sends the part numbers you ask about to distributor APIs; PartsPlan does not store the results.
- **Kept by PartsPlan:** request records (tool, time, result), as described in the [privacy policy](https://partsplanai.com/en/privacy).

## Limits

- Answers point to the document and page they were read from; missing information is not estimated.
- An empty result covers the PartsPlan archive only. The manufacturer's site may still have the document.
- An archived copy may not be the manufacturer's current edition.

[Website](https://partsplanai.com/en) · [Privacy](https://partsplanai.com/en/privacy) · [Terms](https://partsplanai.com/en/terms) · Support: hello@partsplanai.com
