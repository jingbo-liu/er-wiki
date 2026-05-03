---
event_id: TICKER-YYYYQX
ticker: TICKER
period: YYYYQX
source_state: missing
updated_at:
---

# Source Profile

## Accepted Sources

| Data Type | Source Label | Authority | Access | Completeness | Original Path | Derived Path | Notes |
|---|---|---|---|---|---|---|---|
| company_release |  | regulatory_primary / official_primary | stable | complete | originals/ | derived/ |  |
| sec_filing |  | regulatory_primary | stable | complete | originals/ | derived/ |  |
| earnings_call |  | official_transcript / official_webcast_only / third_party_transcript_with_official_webcast / third_party_transcript_only / manual_user_provided / missing |  |  | originals/ | derived/ |  |
| market_reaction |  | broker_user_confirmed / third_party |  |  | originals/ | derived/ |  |

## Derived Copies

| Derived Path | Derived From | Method | Notes |
|---|---|---|---|
| derived/ | originals/ | copied / extracted / converted / manual_transcribed / parsed |  |

## Minimum Completeness Gate

- company_release:
- earnings_call:
- market_reaction:

## Source Exceptions Requiring Human Confirmation

- 

## Rejected / Not Used

| Source | Reason |
|---|---|
|  |  |
