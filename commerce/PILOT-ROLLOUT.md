# Dream Commerce pilot rollout (internal staging only)

Prepared 2026-12-09. This plan is **not** an authorization to publish products or charge customers.

## Storefront finding
Cloudflare zone `dreamprotocol.ai` currently routes `shop.dreamprotocol.ai/*` to Worker `dreamprotocol-business-analyzer`; there is no separate commerce Worker among the scripts returned by the account listing. The shop URL was not retrievable through the public web fetch used in this review. **Do not alter this route** without first inspecting the Worker and confirming the existing checkout architecture.

## Candidate order
1. **Twelve-book productivity planner**: the highest provisional ticket; look for licensed/original artwork and domestic production.
2. **Woven three-tier hanging basket**: strong visual demo, but thin margins and load/fit returns.
3. **Tear-away microfiber roll**: lowest technical risk, but severe commodity price pressure.

All products remain **supplier-validation-required**, not ready for sale. Provisional prices and delivered-cost ceilings are in `pilot-catalog-dec-2026.json`. Cost ceilings use a 30% pre-advertising contribution target, assumed 6% platform fees, 8% creator commission, 5% return reserve and $0.30 fixed processing; they do **not** include advertising or overhead. None is a confirmed supplier quote.

## Release gates
- Verify US warehouse or domestic production, quantity, stock API or update mechanism, tracking events, 3–5-business-day dispatch target, tested delivery SLA, and returns address.
- Document supplier samples, materials, construction quality, sizing, durability, labeling, intellectual property and product-specific legal/compliance review.
- Check current SKU-level demand against non-promotional competition at the *same* pack size and final shipping-inclusive price.
- Validate checkout, taxes, payment processing, fraud checks, customer support, refund workflow, shipping notifications and unit economics end-to-end with no live charge until authorized.
- Confirm that shop domain and Worker routing match the intended commerce code before deployment.
- Have a person approve each exact SKU, final price, imagery, product claims, inventory model and deployment.

## Original short-form concepts (do not publish)
- Planner: “Stop carrying an entire year around. Carry only the month you're living in.” Show swapping January's notebook into a bag.
- Door baskets: “This empty door gave me three extra shelves in 10 seconds.” Show installation with accurate load and door-fit demonstration.
- Microfiber: “One roll. Clean it, wash it, use it again.” Show tear, use and laundry cycle without untested performance claims.

## Dream Protocol B2B tie-in
Build a human-reviewed demonstration that ingests supplier inventory/price feeds, flags failed landed-cost gates, writes draft catalog records, and creates shipping/returns follow-up tickets. Label simulated examples clearly. Never claim these workflows are deployed or clients are using them unless verified.

## Exclusions
Do not launch Christmas cabinet bows, cedar garland, powered pet toys, lithium-powered desk accessories, patented pet enrichment designs or recalled/noncompliant products through this pilot. These were previously rejected, unverified or seasonally risky.
