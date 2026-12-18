# MedContracts for Grok Bot and Cursor

[MedContracts](https://medcontracts.ai) reviews employment contracts and offer letters for healthcare professionals
in the United States: physicians, nurse practitioners, physician associates and assistants, registered nurses,
dentists, pharmacists and other clinicians. This plugin connects Grok Bot and Cursor to your MedContracts account.

## What you can do

- **Review a contract.** It can be a PDF, a Word file or pasted text. Starting a review uses your account's credits,
  and only after you confirm.
- **See where a review stands and what it flagged:** each term with the clause it cites, what it means for you and the
  market figure behind it.
- **See your pay:** what you'd take home, how the pay compares with the market and what the place is like.
- **Compare two to four of your offers** side by side, including Year 1 pay.
- **Ask MedContracts** anything about your offers and contracts.
- **Get Word redlines** with tracked changes: the whole contract with MedContracts' suggested wording, and your
  counter on its own.
- **Get an attorney's review, if you want one.** Check where an attorney review stands, read the attorney's cover memo, clause notes and call points, or request a review in the states MedContracts covers. A request uses an attorney review from your plan or a purchased review credit. MedContracts checks state coverage on medcontracts.ai before you pay.

Everything stays in your MedContracts account.

## Connect

1. Add MedContracts from the plugin marketplace in Grok Bot or Cursor.
2. Choose **Authenticate**, or **Connect**. MedContracts opens in your browser.
3. Sign in to MedContracts, or create an account at [medcontracts.ai](https://medcontracts.ai). Check what the
   connection can do, then choose **Allow**.

To disconnect, go to **Settings › Security & sign-in › Connected apps** in MedContracts.

The connection uses OAuth, with no API key. The server is `https://medcontracts.ai/mcp`.

## Tools

| Tool | What it does | Changes your account |
|---|---|---|
| `list_offers` | Lists your offers and where each review stands | No |
| `get_review` | Says whether a review is done, and gives its summary and flagged terms | No |
| `get_counter` | Gives the counter MedContracts drafted and the employer email | No |
| `add_to_counter` | Adds a flagged term to your counter draft | Changes your counter draft only (nothing is sent) |
| `keep_as_written` | Removes a flagged term from your counter draft | Changes your counter draft only (nothing is sent) |
| `compare_offers` | Compares two to four offers, including Year 1 pay | No |
| `get_pay_and_place` | Gives take-home pay, the market comparison and the place | No |
| `ask_medcontracts` | Answers a question about your offers and contracts | Counts toward your daily questions |
| `create_upload_link` | Makes a one-time upload token that expires after 15 minutes | Holds the file for up to an hour, until you confirm a review |
| `prepare_review` | Says what a review will cost, without starting it | No credits used |
| `confirm_review` | Starts the review you confirmed | Uses credits |
| `get_redline_link` | Gives links to the Word redlines, which open when you're signed in | No |
| `get_attorney_review` | Gives an attorney review's status and, once sent, the attorney's cover memo, clause notes and call points | No |
| `request_attorney_review` | Requests an attorney review of a contract you confirmed, in covered states (takes the offer and, if the contract doesn't establish a state, a 2-letter state code) | Uses an attorney review from your plan or a purchased review credit, and sends the contract to an independent licensed attorney |

## What's in this repo

- `.cursor-plugin/plugin.json`: the Cursor plugin manifest.
- `plugin.json`: the Agent Plugins manifest.
- `mcp.json`: the MedContracts MCP server.
- `skills/review-a-contract/SKILL.md`: how the assistant uses the tools.
- `assets/logo.png`.

## Privacy and support

- [Privacy Policy](https://medcontracts.ai/privacy)
- [Terms](https://medcontracts.ai/terms)
- [Support](https://medcontracts.ai/support)

MedContracts isn't a law firm, and its reviews aren't legal advice. Attorney reviews on medcontracts.ai come from
independent licensed attorneys.

## License

MIT. See [LICENSE](LICENSE). Published by Cerin Labs, LLC.
