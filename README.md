# Geodesic Sash Marking of Flat Corrugated Cases for Lot and Expiry Legibility on All Six Faces

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Manufacturing & Robotics](https://unpatentable.org/innovation/?domain=manufacturing-robotics)
**Subdomain:** [Supply Network Resilience](https://unpatentable.org/innovation/?domain=manufacturing-robotics&subdomain=supply-network-resilience)

---

### Why We Invented This Technology
Warehouse receivers, small-shop stockroom clerks, pharmacy and clinic staff, and repair technicians (roughly 100+ million workers worldwide who receive or put away goods) repeatedly have to pick up, turn, or unstack cartons just to find the one face carrying the label, lot number, or expiry date, because the identifying information is printed on a single side and is hidden whenever the box is stacked, shelved, or palletised. Each hunt costs only 10-30 seconds, but it happens billions of times a day; it also causes mis-picks, expired stock being issued, and slow recalls or shortage responses when staff cannot quickly see which lot they actually hold. These figures are my own order-of-magnitude estimates, not measured data, and I did not run a search to check for existing solutions (GS1 multi-face labelling guidance and RFID exist but are costly or rarely followed by small suppliers). If nothing changes, the cost is a steady drain of labour hours and slower, more error-prone stock identification exactly when a disruption makes speed matter.

### The Innovation
## Abstract
A corrugated case is marked while it is still a knocked-down flat (KDF), when its six future outer faces lie in only two planes. One straight 45° stroke per KDF side (an inkjet swath or a plain rectangular label strip) runs from a major flap, across a corner of the adjoining length panel, onto the neighbouring width panel. After erection the two strokes sit around antipodal vertices as arcs of one hexagonal geodesic, so every face carries lot and expiry. A two-fold-symmetric legend lattice makes a copy readable at exactly 45° from upright in any of the 24 resting orientations. A translation-invariant rail code adds standoff camera reading.

## Background & Prior Work
Variable data (lot, expiry) is normally applied after sealing, to one or two faces, by case coders or print-and-apply labellers. Recalled options for wider coverage:
- GS1 guidance favours labels on more than one side.
- Corner-wrap applicators cover two adjacent faces.
- Non-indexing roll coders repeat a legend along one face.
- Tiled watermarks (Digimarc) cover all faces but carry static, device-only data.
- RFID needs readers.
- KDF case printers (e.g., Iconotech) print flat cases panel by panel.

Search found three near neighbours, each read from search summaries only:
- US 10,843,838 labels formed boxes so the label is visible on the top and two sides.
- US 3,048,324 routes a tear strip diagonally across one closing flap and adjoining walls. The geometry is similar, but the purpose is opening and nothing variable is carried.
- US 11,584,010 puts QR identifiers on KDFs.

None was reported to disclose a single straight variable-data stroke per KDF side, placed so that erection distributes it over three faces at each of two antipodal vertices.

## Competitive Landscape & Strategic Edge
Coding vendors (Videojet, Domino, Markem-Imaje, Keyence, FoxJet) and labelling vendors compete on print quality on erected cases. There, leading, trailing and bottom faces are awkward, so six-face coverage needs roughly six heads plus a turn, or several 3-D wipe-down applicators. RFID and watermark vendors move reading to devices and leave the human-readable gap open. The blind spot is temporal: the industry marks the carton after it becomes a 3-D object. Before erection, every outer face is reachable from two flat sides, and a straight line on the flat tube is a geodesic of the finished box. Two fixed heads on a flat feed therefore do the whole job, with no 3-D handling.

## Core Concept
**Inversion and geometry.** A regular slotted container (RSC) leaves the box plant as a glued flat tube. Each KDF side exposes one length (L) panel with both of its major flaps and one width (W) panel. The major flaps become the outer top and bottom.
- Stroke X starts on the bottom major flap of one L panel, crosses the flap score, cuts the panel corner, and crosses the unfolded panel score (or manufacturer's joint) onto the adjacent W panel.
- Stroke Y, on the other KDF side, does the same from the top major flap of the other L panel.
- Erection places X on {bottom, L, W} around one vertex and Y on {top, L′, W′} around the body-diagonal opposite vertex, covering all six faces.

At 45° both strokes are arcs of one closed curve, the section of the box by a plane normal to a body diagonal. Elementary unfolding shows this curve is a closed geodesic of length √2(a+b+c) on an a×b×c box, and that it exists whenever the largest dimension is smaller than the sum of the other two. The sash method needs only the two open arcs, so it works for any proportions. Two short rectangles at antipodal vertices are the minimum, because one short flat strip can reach at most three mutually adjacent faces.

**Placement rules.** Let w be the stroke width and u the distance from the vertex at which the centreline crosses the flap score. At 45° it crosses the panel score at the same distance u.
- Slot clearance: u ≥ √2(w/2 + m), with m ≥ 8 mm, so the stroke never bridges the flap slot or touches the hidden minor flap.
- Middle segment (L panel): full-width usable length is √2·u − w.
- End segments (flap and W panel), each of centreline length s_e: usable length is s_e − w/2.
- Flap depth and W-panel width must be at least (s_e + w/2)/√2. On the flap this is measured clear of any opaque seam tape; transparent tape may overlap.
- Panel height must be at least u + (s_e + w/2)/√2.

Angles of 30–60° are permitted for squat cases, with the same derivation.

**Legend lattice.** The stroke carries a free-running periodic pattern, so no print registration to the case is required.
- Two text lanes run along the stroke axis. Each repeats a block of length b ("EXP 2027-03-14" over "LOT AB12345") at period p.
- The second lane is rotated 180° and shifted p/2, giving two-fold (p2) symmetry.
- Any segment with usable length ≥ b + p/2 contains one complete block in each reading direction.
- A stacked box presents face edges square to the viewer and the stroke lies at 45° to those edges. One copy is therefore always tilted exactly +45° or −45° from upright, in all 24 orientations. It is never sideways or inverted.
- A GS1 DataMatrix carrying AIs (01), (17) and (10), 12 mm square with 0.5 mm modules, alternates with the text blocks.

Example A, direct print:
- w = 50 mm, 5 mm cap height, b = 50 mm, p = 70 mm.
- u ≥ 96 mm, s_e = 110 mm, stroke length ≈ 356 mm.
- Box width ≥ about 191 mm, panel height ≥ about 192 mm.
- A rule-of-thumb legibility distance is 1–1.5 m (cap height ≈ distance/200–300).

Example B, label strip:
- w = 25 mm, 3 mm text, b = 30 mm, p = 40 mm.
- u ≥ 53 mm, s_e = 62.5 mm, strip length 200 mm.
- Box width ≥ about 106 mm.
- The two strips total 100 cm², less than one 4×6-inch label (about 155 cm²).

**Rail lane (optional, 50 mm strokes).** A third lane holds bars parallel to the stroke axis and continuous along it.
- 14 modules of 1.25 mm: framing "110" and "01", 8 data bits and 1 parity bit.
- Data is the expiry ISO-week index modulo 256, an unambiguous window of about 4.9 years.
- Every perpendicular transect is identical, so a reader needs no along-axis synchronisation and may average K transects. Noise falls by about √K for uncorrelated pixel noise.

**Sash station.**
1. KDFs from the bundle slide on a belt against a fence set so the scores lie at 45° to travel.
2. Two fixed heads, one above and one below through a belt gap of about 60 mm, each print one swath. Thermal inkjet stitched to 50 mm or one piezo case-coder head will do, with throw ≤ 3 mm and hold-down wheels to control warp.
3. Lateral head offset sets the perpendicular vertex-to-centreline distance δ = u/√2. A tolerance of ±5 mm is acceptable.
4. A photo-eye starts printing and an encoder clocks it. At 0.5 m/s a 356 mm stroke takes about 0.7 s.
5. A camera verifies the DataMatrix against the production order. Printing is count-limited per lot, and unprinted KDFs are purged at changeover.
6. Marked KDFs load into the unmodified erector magazine.

In the label embodiment, two wipe-on applicators replace the heads, or an operator uses a 45° jig. Application is onto a flat surface, with no 3-D wipe-down.

**Reading layer, borrowed from remote sensing.** Racking scenes concentrate edge energy at 0° and 90°, so ±45° bands are isolated with oriented (Gabor or steerable) filters, as in lineament extraction. The rail provides a coarse tier and the DataMatrix a fine tier. Across a pallet face the sashes form a regular diagonal lattice, and a carton whose rail code differs appears as a lattice defect, flagging a mixed lot.

**Generalisation.** For other styles (half-slotted containers, full-overlap cases, wrap-arounds), a net-stroke-cover search generates the strokes.
- Input: the flat net, with each region tagged by its final outer face and its accessible side.
- Search: angle in 1° steps and offset in 2 mm steps.
- Objective: maximise the minimum usable segment length.
- Constraints: exclusion zones for slots, glue laps, hand holes, tape and existing graphics.
- Output: the fewest straight strokes whose union covers six faces.

Optional embodiments:
- Parallel strokes spaced along the same geodesic family, for corners likely to be occluded.
- A single strip pressed over a vertex of an already-erected box, for receiving docks.

## Physics & Logical Feasibility
- **No wrinkling or stretch.** A straight line on the unfolded tube is by definition a geodesic of the folded polyhedron, so a rectangular strip or straight swath lies flat on every face it crosses. Panel and flap scores hinge about the outer liner, which is continuous and nearly inextensible. A strip adhered to it rides the outside of each fold without stretch. At the manufacturer's joint a discontinuity of 1–3 mm is expected, tolerable for print and a minor wrinkle risk for labels.
- **Hidden flaps.** Minor flaps are never marked.
- **Printing.** Throw, resolution and speed are within ordinary case-coder ranges. The upward-firing head needs an engine rated for that attitude; otherwise the bundle is flipped and passed twice.
- **Optical range (estimate).** At about 0.29 mrad per pixel (4000 pixels across about 66°) and 2.5 pixels per module, the rail reads to about 1.7 m, against about 0.7 m for the DataMatrix.
- **Assumptions.** Lot and expiry are known before erection, and kraft contrast is adequate.

## Implementation Readiness & Key Constraints
- **Months 0–3.** Write the placement calculator and net-stroke search. Run manual jig trials with strips on 5–10 case sizes. Measure legibility and decode rates in all 24 orientations.
- **Months 3–9.** Build the bench sash station from an angled-fence belt, two commodity inkjet engines, an encoder and a verification camera. Run it ahead of a commercial erector.
- **Months 9–18.** Pilot on one packing line and release open design files and reader code.
- **Cost.** Station hardware is estimated in the low tens of thousands of dollars, which keeps development under the $100,000 ceiling.
- **Dependencies.** Reliable KDF singulation, since warped bundles and glue squeeze-out are known feeder nuisances. Ink adhesion on recycled or coated liners. Free corner zones in existing artwork. Operator discipline at lot changeover.
- **Limits.** Very small cases (width below about 100 mm) need narrower strokes or registered printing.

## Utility & Purpose
Every exposed face of every carton shows lot and expiry near a corner, at a constant, predictable tilt. Receivers, stockers and pickers no longer rotate, lift or unstack cartons to find a label. During recalls, shortages or cold-chain incidents, staff or a phone camera can sweep a rack face and separate affected lots without touching stock. Beneficiaries include food banks, pharmacies, hospital stores, grocery back rooms, humanitarian depots and small manufacturers that cannot afford RFID. First-expired-first-out picking becomes a glance rather than a handling task, and manual handling strain falls. The labour scale in the problem statement is a rough estimate and is not verified here.

## Potential Applications & Impact
- **Immediate uses.** Food and beverage cases, pharmaceutical shippers, medical consumables, relief-supply cartons and e-commerce replenishment stock.
- **Robotics.** Depalletising and picking cells gain an identity cue that is orientation-agnostic, removing re-grasp or re-scan cycles when a label faces away.
- **Automated counting.** Drone or forklift-camera cycle counts can use the rail tier at lower resolution than barcodes need.
- **Box plants.** Digital presses could pre-print sash zones or run the stroke as a late-stage service.
- **Wider effect.** The pre-erection, net-space design rule may extend to handling marks, hazard symbols and returnable-packaging identifiers. The translation-invariant rail could inform coarse-tier symbology work. Open publication keeps a simple geometric rule available to low-resource supply chains.

## Market/Adoption Feasibility (If Applicable)
- **Consumables.** Ink only for direct print, or about 100 cm² of commodity label stock per case for strips. Estimated cost is at or below a conventional case label.
- **Capital.** Two heads and a flat feed, against six heads and a turn for brute-force six-face coding.
- **Line changes.** Erectors, sealers and palletisers are unchanged.
- **Scaling.** A jig and a desktop strip printer serve small packers. The sash station serves automated lines.
- **Barriers.** Artwork owners must free the corner zones. Retailer and GS1 label-placement specifications still apply, so the sash supplements the compliance label. Coding vendors may be slow to support oblique KDF feeds.
- **Enablers.** Cheap high-resolution inkjet, ubiquitous phone cameras and existing GS1 DataMatrix parsers.

## Risk & Counterarguments
- **Mislabelling.** Pre-erection marking can leave marked cases over at lot changeover. Count-limited printing, verification and purge rules are mandatory, and regulated sectors will need change control.
- **Bottom-face wear.** Bottom segments scuff on conveyors.
- **Occlusion.** Corner boards, strapping, shelf lips or crushed corners can hide a sash. Parallel strokes mitigate this but add ink.
- **Reading tilt.** Text at 45° is slower to read than upright text, and acceptance needs user testing.
- **Print contrast.** Contrast on dark recycled liners may be marginal.
- **Obviousness.** Flat-case printing and corner labels both exist, so the claimed advance is the specific stroke geometry and lattice rules.
- **Ethics.** No ethical concerns are foreseen.

## Open Questions & Future Research Directions
- How do reading speed and error rate at ±45° compare with upright labels and with p4 (four-direction) lattices on axis-aligned strokes?
- Which stroke angle and offset maximise visibility under real occlusion statistics?
- How durable are the bottom-face segments?
- What are rail-tier decode rates versus distance, blur and stretch-wrap glare?
- Can stroke printing be integrated at the erector pick station to remove pre-marked inventory?
- How should the method extend to die-cut and wrap-around styles, shrink-wrapped trays and returnable totes?
- Should the rail lane and sash geometry be proposed to standards bodies as a supplementary mark?

## Novelty Threshold Justification
**Medium Novelty.** The constituent ideas (flat-case printing, multi-face labels, repeated legends) are known. The closest art found:
- [US 10,843,838](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10843838): three-side label visibility on formed boxes.
- [US 3,048,324](https://patents.google.com/patent/US3048324): a diagonal tear strip across a flap and adjoining walls.
- KDF case printers (recall).

New relative to these:
1. One straight variable-data stroke per KDF side, positioned by stated inequalities so that erection yields antipodal three-face coverage.
2. The 45°, p2 legend lattice bounding reading tilt in all 24 orientations.
3. A translation-invariant rail lane.
4. The net-stroke-cover procedure.

Three searches cannot exclude undiscovered disclosures.

## References & Prior Art Checks
- GS1 General Specifications (logistic label placement; GS1 DataMatrix AIs 01/10/17). Recall.
- Digimarc tiled packaging watermarks; Iconotech flat-case printers; non-indexing roll coders. Recall.
- US 10,843,838: https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10843838
- US 3,048,324: https://patents.google.com/patent/US3048324
- US 11,584,010: https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11584010
- EPS direct print on flat cartons: https://epsvt.com/printing-on-corrugated-cardboard-paper/
- Weiss, J. Geometry and Graphics 23 (2019): https://www.heldermann-verlag.de/jgg/jgg23/j23h2weis.pdf
- Demaine et al., geodesic paths through all faces: https://erikdemaine.org/papers/HamGeodesic_JCDCGGG2022/paper.pdf

**Prior art searched:**
1. "patent label strip applied diagonally across carton blank score lines before erection visible on three faces of box corner lot expiry". Used US 10,843,838 and US 3,048,324.
2. "knocked-down flat corrugated case printing before erecting lot code on all six sides flaps and panels single pass inkjet". Used the EPS page; the vendor case-coder pages confirmed erected-case practice.
3. "single diagonal band crossing all six faces of box closed geodesic cuboid 45 degree label or print on flat knocked-down case identification any orientation". Used Weiss, Demaine et al. and US 11,584,010.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/geodesic-sash-marking-of-flat-corrugated-cases-for-lot-and-expiry-legibility-on-all-six-faces)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-geodesic-sash-marking-of-flat-corrugated-cases-for-lot-and-expiry-legibility-on-all-six-faces)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-geodesic-sash-marking-of-flat-corrugated-cases-for-lot-and-expiry-legibility-on-all-six-faces)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Geodesic-Sash-Marking-of-Flat-Corrugated-Cases-for-Lot-and-Expiry-Legibility-on-All-Six-Faces.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Geodesic-Sash-Marking-of-Flat-Corrugated-Cases-for-Lot-and-Expiry-Legi.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Geodesic-Sash-Marking-of-Flat-Corrugated-Cases-for-Lot-and-Expiry-Le.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/DQYHF5NVJtGu4OjR5GWD1uHzjFgctQHHe9QW-FbPXjA)
- [View Implementation Guide on Arweave](https://arweave.net/V-DYWEmrbsv1dteD2jENP8nyLwyxWkSKdbwZFwjSgVU)

**Suggested Citation:**
> Unpatentable.org (2026). *Geodesic Sash Marking of Flat Corrugated Cases for Lot and Expiry Legibility on All Six Faces.* Defensive Publication Series.
> https://unpatentable.org/innovation/geodesic-sash-marking-of-flat-corrugated-cases-for-lot-and-expiry-legibility-on-all-six-faces

---

```json
{
  "domain": "Manufacturing & Robotics",
  "subdomain": "Supply Network Resilience",
  "published": "2026-12-02",
  "arweave_main_tx": "DQYHF5NVJtGu4OjR5GWD1uHzjFgctQHHe9QW-FbPXjA",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "V-DYWEmrbsv1dteD2jENP8nyLwyxWkSKdbwZFwjSgVU",
  "value_unlocked": "$15B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
