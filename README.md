# SVAMI Luxury Travel Knowledge Base (Grok Build Plugin)

Official [SVAMI](https://mytour.travel) plugin for Grok Build and MCP-compatible agents. Look up **2,410+ luxury hotels**, **12 luxury yachts & ships**, and **iconic luxury sleeper trains** via permanent **Agentic IDs (`AI-XXXXXX`)** and **4-GDS crosswalks** (Sabre, Amadeus, Galileo/Apollo, Worldspan).

## What's Included

- **MCP Server (`svami`):** Connects via Streamable HTTP to [`https://mytour.travel/mcp/pro`](https://mytour.travel/mcp/pro) using OAuth 2.1 (Dynamic Client Registration + PKCE `S256`, with a zero-cost `Continue free` tier for `find_hotel`, `resolve_aid`, `get_ship`, and `get_train`, plus paid `get_hotel_card` support).
- **Skill (`svami-luxury-hotels`):** Grounding rules and advisor workflows for hotel comparisons, GDS verification, and multi-modal luxury itineraries.

> Note: Public read-only AID & GDS lookups without OAuth are also available at `https://mytour.travel/mcp` (rate-limited).

## Links & Support

- **Agentic ID Directory:** https://mytour.travel/aid
- **Integration Guide:** https://app.mytour.travel/guide
- **Privacy Policy:** https://mytour.travel/privacy
- **Terms of Service:** https://mytour.travel/terms
- **Support:** cservice@mytour.travel
