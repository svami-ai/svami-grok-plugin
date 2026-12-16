---
name: svami-luxury-hotels
description: Resolve luxury hotels, yachts, and sleeper trains via permanent SVAMI Agentic IDs (AI-XXXXXX), cross-reference Sabre/Amadeus/Galileo/Worldspan GDS codes, and retrieve verified property cards, room categories, dining venues, wellness facilities, policies, and seasonal offers.
---

# SVAMI Luxury Travel Advisor Skill

Use the connected **SVAMI** MCP server (`https://mytour.travel/mcp/pro`) whenever a traveler or advisor asks to identify, verify, or compare luxury hotels, ultra-luxury yachts/ships, luxury sleeper trains, GDS booking codes, room categories, dining venues, policies, or active seasonal/festive programmes.

## 1. Core Grounding Rules

1. **Resolve first, never guess:** Every luxury hotel, ship/yacht, and train in SVAMI has a permanent **Agentic ID (AID)** formatted `AI-XXXXXX` (6 Crockford Base32 characters: `0-9`, `A-Z` without `I`, `L`, `O`, `U`). Always cite the exact AID alongside the property name.
2. **Exact match only:** If `resolve_aid`, `get_ship`, `get_train`, or `get_hotel_card` returns `AID_NOT_FOUND`, report clearly that no property matches that identifier. Never substitute a nearby or similarly named hotel.
3. **Handle ambiguous GDS codes transparently:** When `find_hotel` returns multiple candidates for a GDS code or query, present the candidates with their AIDs and cities rather than guessing one.
4. **Respect tier boundaries cleanly:** If `get_hotel_card` returns `PLAN_UPGRADE_REQUIRED`, answer as much as possible using the free read-only tools (`find_hotel`, `resolve_aid`, `get_ship`, `get_train`) and inform the user they can activate a gift code or subscribe at `https://app.mytour.travel/?surface=dev` — their existing connector unlocks full cards automatically without reconnecting.

## 2. Tool Selection Playbook

| Need | Tool | Notes |
| --- | --- | --- |
| Search hotels by name, alias, city, country, or any GDS code | `find_hotel` | Accepts `q`, `city`, `sabre`, `amadeus`, `galileo`, `worldspan`, `limit`. |
| Verify exact hotel/ship/train identity, 4-GDS crosswalk, official URL, and awards | `resolve_aid` | Accepts `aid` (forgiving input: lowercase or missing `AI-`). |
| List, search, or inspect luxury yachts & ships | `get_ship` | Omit both `aid` and `q` to list all 12 vessels; pass `aid` (e.g. `AI-QZ6NQ1`, `AI-X27P29`, `AI-FFDMMX`) for full details. Paid plans enrich cabins and dining. |
| List, search, or inspect luxury sleeper trains | `get_train` | Omit both `aid` and `q` to list tracked luxury trains; pass `aid` (e.g. `AI-C9NDGD` La Dolce Vita Orient Express, `AI-NDKY31` L'Orient Express). Paid plans enrich cabins, routes, and dining. |
| Fetch full hotel card: multilingual names, address, IATA city code, geo, rooms, dining, spa, policies, festive/seasonal offers | `get_hotel_card` | Accepts `aid` or `sabre`, plus optional `include` (`identity`, `units`, `kb`). Requires active paid SVAMI plan (meters 1 query). |

## 3. Recommended Advisor Workflows

### A. Side-by-Side Luxury Hotel Comparison
1. Call `find_hotel` for each candidate property (or city) to obtain canonical AIDs.
2. On paid plans, call `get_hotel_card` for each AID (use `include="identity,units,kb"` or omit `include` for the full card).
3. Present a clean comparison table covering:
   - **Identity & Booking:** Property name, Agentic ID (`AI-XXXXXX`), Group/Brand, IATA city code, and all 4 GDS codes (Sabre, Amadeus, Galileo/Apollo, Worldspan).
   - **Accommodation:** Room/suite categories, interior area (m²), and bedding configurations.
   - **Dining & Wellness:** Signature restaurants, bars, Michelin recognition, spa & pool facilities.
   - **Logistics & Policies:** Check-in/check-out times, airport transfer distance, family/pet policies.
   - **Active Seasonal & Festive Programmes:** Highlight current/upcoming offers (`kb.offers`) with exact validity dates and booking codes when present.

### B. GDS Crosswalk & Booking Desk Verification
1. When an advisor provides a single GDS code (e.g. Sabre `LW 004778` or Amadeus `CJ NKGCAP`), call `find_hotel` with the matching GDS parameter (or `q`).
2. Call `resolve_aid` on the confirmed AID to return all 4 GDS codes (`sabre`, `amadeus`, `galileo_apollo`, `worldspan`) and the official hotel website.
3. Flag `status: "temporarily_closed"` prominently whenever a property is temporarily closed (its GDS codes are intentionally hidden until reopening).

### C. Multi-Modal Ultra-Luxury Itineraries (Hotels + Yachts + Trains)
1. Combine `find_hotel` / `get_hotel_card` for pre/post stays with `get_ship` for luxury yacht voyages and `get_train` for European rail journeys (`La Dolce Vita Orient Express`, `L'Orient Express`).
2. Clearly distinguish `operating` vessels/trains from `pre_opening` upcoming launches.
