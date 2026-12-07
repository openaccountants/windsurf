# OpenAccountants for Windsurf

Use [OpenAccountants](https://www.openaccountants.com) tax skills inside Windsurf via the Cascade panel's MCP support.

Skills include accountant-reviewed versions and source-cited drafts. Check the [current catalogue](https://www.openaccountants.com/skills) and [review method](https://www.openaccountants.com/review-method) for each skill's review status, reviewer, version and review date. Authorship or a jurisdiction lead's name does not establish professional review of every skill version.

## Install (manual, ~30 seconds)

Open `~/.codeium/windsurf/mcp_config.json` (create it if it doesn't exist) and add:

```json
{
  "mcpServers": {
    "openaccountants": {
      "serverUrl": "https://www.openaccountants.com/api/mcp"
    }
  }
}
```

Restart Windsurf. Open Cascade, type a tax question, and the agent will call OpenAccountants automatically. Hosted tool calls allow limited guest use, then prompt for a free OpenAccountants sign-in (OAuth 2.0, per the [server card](https://www.openaccountants.com/.well-known/mcp/server-card.json)).

## Install (via Marketplace, when listed)

1. Open Windsurf → click the **MCPs** icon in the Cascade panel's top-right menu (or open `Windsurf Settings → Cascade → MCP Servers`)
2. Search **OpenAccountants**
3. Click **Install**
4. Restart Cascade

> Status: marketplace listing pending — discoverable via [Smithery](https://smithery.ai) (the upstream registry Windsurf pulls from). Until then, use the manual install above.

## What you get

| Tool | Purpose |
|---|---|
| `start` | Front door — pass `intent` (plus optional `jurisdiction`, `acting_as`, `reason`, `taxpayer_type`) for skills to open with `get_skill` or a menu of skills for that place; empty `intent` lists topics and jurisdiction codes and answers coverage, library review status and plans |
| `get_skill` | Open a skill by `slug` from `start`; returns the method, approval label (`approved` with accountant details or `not_yet_approved`), `section_index` and provenance footer; call again with `sections` (integer indices) or `all_sections: true` for parts not inlined |
| `get_deadlines` | Filing and payment deadlines and recurring filing rhythms for a country or US state (`jurisdiction`, `horizon_days`) |
| `validate_vat_number` | Live VIES check for EU 27 + `XI` (Northern Ireland; use `EL` for Greece) |
| `compute` | Compute tax figures with tested calculators for supported `engine` values using user-supplied `facts` (including `tax_year`) |
| `share_with_openaccountants` | Only when you ask: send an anonymised `note` (no PII), or set `request_review: true` (with `working_paper`, `jurisdiction`, `scenario`, `contact_email`) to request paid accountant review (call is free; work is paid with fee agreed first) |

The first 5 tools are read-only or deterministic calculators; `share_with_openaccountants` sends anonymised notes or review requests only when you ask. See the [server card](https://www.openaccountants.com/.well-known/mcp/server-card.json) for current rate limits and auth details.

## Try it

After installing, ask Cascade:

> *I'm a Maltese freelancer earning EUR 45,000 from foreign clients. What VAT obligations do I have, and is there a small-enterprise scheme I should consider?*

Cascade should call `start({intent: 'VAT', jurisdiction: 'MT'})`, then open the returned skill with `get_skill({slug: 'malta-vat-return'})` (using `sections` or `all_sections: true` for parts not inlined), then walk you through Malta VAT Article 10 vs Article 11, the EUR 35,000 threshold, EU reverse charge logic, the skill's returned approval label (`approved` with accountant details, or `not_yet_approved`) and the provenance footer / review handoff link.

## Disclaimer

These skills produce **working papers, not filed returns**. Preserve each fetched skill's approval label (`approved` with accountant details, or `not_yet_approved`), provenance footer and review handoff. Attribute professional review only when the fetched record shows `approved` with accountant details. No client–accountant relationship is created by reading or applying these skills.

## Links

- Website: [openaccountants.com](https://www.openaccountants.com)
- Skills source: [github.com/openaccountants/openaccountants](https://github.com/openaccountants/openaccountants); [content terms](https://github.com/openaccountants/openaccountants/blob/main/LICENSING.md)
- MCP server: `https://www.openaccountants.com/api/mcp`
- Universal server-card: `https://www.openaccountants.com/.well-known/mcp/server-card.json`
- Verified accountant network: [openaccountants.com/network](https://www.openaccountants.com/network)
- Book a verified accountant: [calendly.com/openaccountants-info/30min](https://calendly.com/openaccountants-info/30min)

## Licence

MIT for this repository. Skill content has separate terms from this wrapper. The source repository's [licensing document](https://github.com/openaccountants/openaccountants/blob/main/LICENSING.md) describes the source-available Open Accountants Skills License, commercial options, third-party copyleft exceptions and prior AGPL releases. Check the terms for the skill version you use.
