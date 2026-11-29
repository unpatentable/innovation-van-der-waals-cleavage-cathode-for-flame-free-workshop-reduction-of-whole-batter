# Van der Waals Cleavage Cathode for Flame-Free Workshop Reduction of Whole Battery Plates

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Manufacturing & Robotics](https://unpatentable.org/innovation/?domain=manufacturing-robotics)
**Subdomain:** [Sustainable Production](https://unpatentable.org/innovation/?domain=manufacturing-robotics&subdomain=sustainable-production)

---

### Why We Invented This Technology
Children and workers living near informal used lead-acid battery (ULAB) recycling in low- and middle-income countries suffer most: a 2020 UNICEF/Pure Earth report counts about 800 million children with blood lead above 5 µg/dL, and a Center for Global Development analysis attributes roughly a third of lead exposure, about 800,000 deaths a year, 8 million DALYs and 180 million lost IQ points, to unsafe battery recycling. Low-temperature, smelter-free lead recovery routes (electrochemical and citrate-leach processes) exist, but from my own background knowledge rather than the search I ran, they are held as proprietary, licence-only technology by a few companies and university spin-outs and engineered for large capital-intensive plants; that patent-holder claim is unverified here. Patents are honestly only one barrier alongside weak enforcement and informal-sector economics, but if nothing changes the 10,000-29,000 informal sites across 90 countries keep open-smelting lead in residential areas, with permanent cognitive damage to the children nearby.

### The Innovation
## Abstract
This concept is a workshop-scale, flame-free route that turns unseparated used lead-acid battery plates and loose paste into metallic lead by solid-state electroreduction in the battery's own diluted acid. Plates are clamped against a reusable flexible-graphite-foil backplane. Lead that forms on the foil's basal planes makes a non-bonded 2D/3D van der Waals heterointerface that conducts electrons yet cleaves when the foil is flexed, so sponge slabs are harvested cold and pressed into briquettes. A coupon cut from a salvaged negative plate acts as a same-couple reference that clamps cathode overpotential, and charge counting defines the endpoint. Sulfur leaves as reusable sulfuric acid, with no smelter, desulfurizing reagent or process-liquid discharge.

## Background & Prior Work
Published non-smelting routes include methanesulfonic-acid dissolution with electrowinning (Aqua Metals, US10340561B2), citrate leaching with calcination, and alkaline solid-phase electrolysis (CN101748277A; US 9257731, which coats PbO paste on a cathode plate and strips the sponge in NaOH). Closer still, direct electroreduction without desulfurization is already published: an acidic solid-phase electrolysis study, suspension electrolysis in dilute sulfuric acid, bagged-cathode reduction in Na2SO4, and a solid-state cell with paste applied to a graphite current collector. The acid electrochemistry is therefore not claimed as new here.

What these share is a plant-style front end. Paste is liberated from grids, then crushed, pressed or suspended, and the product is melted. None of the art found uses whole plates, treats the collector–lead interface as a designed cleavage plane, references the cathode to a salvaged Pb/PbSO4 coupon, or targets a no-flame workshop.

## Competitive Landscape & Strategic Edge
Aqua Metals, ACE Green Recycling and Engitec offer licensed, capital-intensive processes sized for formal plants. Chinese solid-phase electrolysis lines likewise assume breaker-separator front ends and refining kettles. Their shared assumption is that lead must be dissolved or melted on site before it can be sold. The blind spot is the informal operator, who needs the opposite: the liquid in which lead is least soluble, no fire, no reagent supply chain, and a product (cold briquettes) that a licensed refiner or battery maker finishes. The edge of this design is that every consumable except graphite foil and electricity comes out of the dead battery itself: electrolyte, separators, reference electrode and, optionally, anodes.

## Core Concept
**Inversion.** Hydrometallurgy normally picks a lixiviant that dissolves lead, and electrowinning wants a deposit that adheres. This design reverses both. Lead stays solid throughout in dilute sulfuric acid, where lead sulfate dissolves only to a few mg/L, and the cathode is chosen because lead will not bond to it. Flexible graphite foil consists of graphene planes lying parallel to the sheet. Lead neither wets, alloys with nor forms a carbide with graphite, so lead grown on the foil is held by dispersion forces only: a mixed-dimensional (2D/3D) van der Waals heterostructure in the sense of Jariwala et al. Electrons cross the gap; atoms do not. The weakest plane is the Pb|graphene contact or the first graphite galleries (cleavage energy of order 0.3–0.4 J/m², against roughly 1 J/m² cohesion for lead). Separation is therefore expected to occur in a van der Waals gap.

**Sandwich build.** Batteries are opened wet by cutting the lid; nothing is crushed or dried, so no dust is made. Acid is decanted into the process tank and diluted with rinse water to specific gravity 1.05–1.10.
- **Backplane:** flexible graphite foil, 1.5–2 mm thick, density ≥1.3 g/cm³, active height ≤200 mm, gripped above the liquid in a lead bus strip.
- **Charge:** on each face, one layer of positive and negative plates laid flat, with shed paste and case sludge trowelled into the gaps to 3–8 mm total.
- **Retention:** salvaged polyethylene separators cover the faces; perforated polypropylene frames with elastic straps hold 5–20 kPa.
- **Anodes:** rolled lead sheet (2–3 mm, self-coating with PbO2) or IrO2-coated titanium mesh, 10–20 mm away.

The compliant clamping matters. The solid swells as PbO2 becomes PbSO4, then loses about 62% of its volume as PbSO4 (48 cm³/mol) becomes Pb (18 cm³/mol). Grids act as internal conductors, and the foil reaches fragments that have lost theirs.

**Overpotential clamp.** A 2 × 2 cm coupon from a healthy charged negative plate sits in a perforated tube beside the sandwich at mid-height. It is a Pb/PbSO4 electrode in the same acid, so the foil-to-coupon voltage is the cathode overpotential η directly, whatever the acid strength. A microcontroller driving a DC–DC converter runs two stages:
1. **Stage A:** while PbO2 remains, the foil sits positive of the coupon and current is held at a ceiling of 10–30 mA/cm² of foil face.
2. **Stage B:** once η crosses zero, a PI loop adjusts current to hold η at −60 mV (window −40 to −80 mV). η is read IR-free during a 50 ms current interruption each minute, and current is cut if η passes −120 mV.

The reactions are:
- PbO2 + H2SO4 + 2H⁺ + 2e⁻ → PbSO4 + 2H2O
- PbSO4 + 2e⁻ → Pb + SO4²⁻
- Anode: H2O → ½O2 + 2H⁺ + 2e⁻

Temperature is ambient, 20–45 °C.

**Coulometric endpoint and balances.** This is controlled-potential coulometry scaled from milligrams to kilograms.
- **Theoretical charge:** 259 Ah per kg Pb present as PbSO4 or PbO, and 517 Ah per kg present as PbO2. For a typical paste (about 60% of lead as sulfate, 30% as dioxide) this is about 330 Ah/kg (estimate).
- **Endpoint:** counted charge exceeds 0.9 of theory and Stage B current has stayed below 5% of its plateau for two hours.
- **Energy:** about 1.1 kWh per kg of paste lead, at an estimated 2.6–2.9 V and 85% current efficiency.
- **Acid and water:** each kg of lead reduced from sulfate returns 0.47 kg H2SO4 to the liquor, and about 0.11 kg of water per kg lead is consumed at the anode. Rinse water is the make-up, so no process liquid is discharged by design. Acid is bled off for reuse when specific gravity reaches 1.20–1.25.
- **Duration:** an 8 mm layer holds roughly 0.75 Ah/cm², implying about three days at 10 mA/cm² (estimate).

**Cold harvest.** The sandwich is lifted, dipped in two counter-current rinse tubs and unclamped. Flexing the foil to a radius of about 100 mm releases each slab, grids included, with at most a film of graphite that later acts as die lubricant. Slabs go straight into a 20-tonne bottle-jack press with a 50 cm² die (about 39 MPa, several times the yield stress of lead), because wet sponge re-sulfates in air. The product is a briquette of sponge plus grid alloy. Unreduced remnants and anode scale return to the next batch. Where an ingot is required, briquettes can be melted at 350–400 °C under charcoal. At that temperature the equilibrium vapour pressure of lead is roughly seven orders of magnitude below its value at smelting temperature. This step is optional; the primary embodiment uses no flame.

**Optional 2D/2D sentinel.** An offcut of the same foil, burnished with commodity MoS2 dry-lubricant powder, forms a restacked MoS2/graphite heterostructure for anodic stripping voltammetry of lead in water leaving the site (hand-wash, floor wash). A 1 mL sample in pH 4.5 acetate buffer is plated at −1.0 V vs Ag/AgCl for 120–300 s, stripped by anodic sweep and quantified by standard addition. MoS2 is kept out of the acid cell, where its edge sites would catalyse hydrogen evolution. Whether the sulfur-terminated layer improves sensitivity over bare foil is a hypothesis to be tested; bare foil is the fallback.

## Physics & Logical Feasibility
The cathode reaction is the negative-plate charging reaction of every lead-acid battery. Tank formation of plates in dilute acid is routine industrial practice, so conversion of insulating sulfate outward from a conductor is established. Charge, acid and water figures follow from Faraday's law and stoichiometry. The in-plane voltage drop along a 200 mm, 1.5 mm foil (resistivity about 10 µΩ·m) carrying 10 mA/cm² on both faces is about 27 mV, which is why height is capped. Bare graphite evolves more hydrogen than lead does. However, the diffusion-limited flux from saturated acid deposits a lead monolayer in roughly a minute (estimate), after which the surface behaves as lead.

The critical assumptions are:
- the slab cleaves cleanly at the foil;
- hard-sulfated material converts within days at |η| ≤ 80 mV;
- the foil tolerates brief oxidizing contact with PbO2 in Stage A.

## Implementation Readiness & Key Constraints
All parts are purchasable: gasket-grade flexible graphite foil, polypropylene tanks, DC–DC converters, a microcontroller with shunt and millivolt input, and a hydraulic press. A 12–18 month programme within the $250,000 ceiling (estimate) would run in three phases:
1. **Months 1–4:** bench cells of 0.02 m² measuring cleavage, foil wear per cycle, current efficiency and conversion against η.
2. **Months 5–10:** a 10 kg/day rig with stibine, arsine and airborne-lead monitoring, plus assay of briquettes and acid.
3. **Months 11–18:** a 50 kg/day pilot in a partner workshop, with open publication of drawings and firmware.

For scale, 50 kg/day of paste lead needs about 810 A average. That is roughly fifty 0.2 × 0.4 m double-sided foils in ten series-connected tanks, each drawing about 81 A at 2.75 V (about 2.2 kW in total). Dependencies are reliable DC power, a briquette buyer and gas-monitoring access.

## Utility & Purpose
The problem statement attributes roughly 800,000 deaths a year to unsafe battery recycling; those figures are the requester's and were not verified here. The dominant exposure sources are smelting fume, dry paste dust and dumped acid. This route removes each by design: no high-temperature step, wet handling of uncrushed plates, and acid kept in a closed loop as a product. Beneficiaries are informal recyclers and their neighbours, battery rebuilders who can reuse the acid, and licensed refiners who receive compact, sulfur-poor feed. Immediate use cases are collection points, battery retailers and scrap dealers handling tens of kilograms a day.

## Potential Applications & Impact
- Off-grid solar operators and telecom-tower maintainers could reduce end-of-life batteries on site using photovoltaic power, since the cell tolerates interruption: it simply rests as a charged lead-acid couple.
- Formal recyclers could use the whole-plate sandwich as a low-sulfur pre-treatment that removes sulfur dioxide and soda slag from their kettles.
- Training programmes could use the coulometric log as an auditable record of lead recovered per battery.

More broadly, treating the collector–product interface as a designed van der Waals cleavage plane may transfer to other solid-state electroreductions in which the product welds to metal cathodes. Pairing a same-couple reference with exhaustive coulometry is a general low-cost template for moving analytical electrochemistry onto a workshop floor. Both points are prospective.

## Market/Adoption Feasibility (If Applicable)
A 50 kg/day kit is estimated at $4,000–8,000 (foil, tanks, converters, controller, press, anodes); this is an unvalidated estimate. Electricity at 1.1 kWh/kg is a small fraction of lead's value at typical tariffs. Adoption barriers are the working capital tied up in a three-day batch, a likely price discount on briquettes against ingots, and the need for a refiner or battery maker willing to buy them. Enablers are cheap DC–DC electronics, falling photovoltaic costs, expired or open chemistry, and extended-producer-responsibility schemes that could pay collection hubs for documented, flame-free recovery.

## Risk & Counterarguments
- **Toxic gas.** Antimony- and arsenic-bearing plates can release stibine and arsine at a cathode in acid. The clamp lowers the driving force (a Nernst estimate gives an equilibrium stibine fraction of order 10⁻⁵ in any evolved gas at −60 mV, against 10⁻² at −120 mV) but does not exclude it. Open-air siting, vented lids and pilot gas monitoring are mandatory.
- **Other failure modes.** Hard sulfate may convert too slowly. Lead may key into foil pores and shorten foil life. Briquettes may retain sulfate, and operators may bypass the clamp for speed.
- **Unaddressed streams.** Acid handling, oxygen and hydrogen venting, and case plastics still need management.
- **Regulatory.** Regulators may object to equipping unlicensed sites; deployment should sit inside licensing and take-back programmes.

## Open Questions & Future Research Directions
- What are cleavage yield and foil loss per cycle, and do denser or resin-impregnated foils improve them?
- What η and acid strength maximise conversion rate of hard-sulfated positives without gas evolution?
- Does pre-shorting positive and negative plates in acid shorten Stage A and spare the foil?
- Does 2–5 wt% flake graphite mixed into thick sludge layers speed conversion enough to justify the extra hydrogen evolution before it is lead-coated?
- What impurity levels (iron, antimony, chloride) accumulate in recycled acid, and when must it be bled?
- What are briquette density, sulfate content and storage stability?
- Does the MoS2/graphite sentinel outperform bare foil?

Later work could add a horizontal tray variant with acid recirculation, and photovoltaic direct drive.

## Novelty Threshold Justification
**Medium Novelty.** Search confirmed that the core electrochemistry is published: direct acid solid-phase and suspension electrolysis of paste ([study](https://www.researchgate.net/publication/342556237_Experimental_Study_About_Recovering_Metal_Lead_By_Direct_Electrolysis_Waste_Lead_Paste), [dilute-acid suspension](https://www.sciencedirect.com/science/article/abs/pii/S1383586625045563)), graphite as a paste collector ([paper](https://www.sciencedirect.com/science/article/abs/pii/S0959652623020267)), and coat-and-strip sponge in NaOH ([US 9257731](https://www.freepatentsonline.com/9257731.html)). The concept was therefore narrowed. Relative to the art found, the new elements are:
- basal-oriented graphite foil used as a reusable van der Waals cleavage plane;
- reduction of whole unseparated plates, with grids as internal conductors;
- a salvaged same-couple reference clamping overpotential, with a coulometric endpoint;
- a cold-briquette, no-flame output for workshops.

Three searches cannot prove absence.

## References & Prior Art Checks
From recall:
- Jariwala, Marks and Hersam, "Mixed-dimensional van der Waals heterostructures", Nature Materials (2017).
- Pavlov, "Lead-Acid Batteries: Science and Technology" (Elsevier).

Found by search:
- [Acidic direct electrolysis study](https://www.researchgate.net/publication/342556237_Experimental_Study_About_Recovering_Metal_Lead_By_Direct_Electrolysis_Waste_Lead_Paste)
- [Dilute-H2SO4 suspension electrolysis](https://www.sciencedirect.com/science/article/abs/pii/S1383586625045563)
- [Role of PbO2 in suspension electrolysis](https://link.springer.com/article/10.1007/s40831-024-00796-4)
- [Bagged-cathode electroreduction](https://www.sciencedirect.com/science/article/abs/pii/S1385894723039396)
- [Graphite-collector solid-state cell](https://www.sciencedirect.com/science/article/abs/pii/S0959652623020267)
- [US10340561B2](https://patents.google.com/patent/US10340561B2/en)
- [CN101748277A](https://patents.google.com/patent/CN101748277A/en)
- [US 9257731](https://www.freepatentsonline.com/9257731.html)

**Prior art searched:**
1. "solid-phase electrolysis spent lead paste direct electroreduction PbSO4 to lead in sulfuric acid electrolyte without desulfurization". Used: the acid, suspension and bagged-cathode papers above.
2. "graphite cathode current collector solid-state electrochemical reduction lead sulfate paste recycling sponge lead detachment 'graphite'". Used: the graphite-collector paper and US10340561B2. No result addressed detachment from graphite.
3. "spent lead-acid battery whole plates used directly as cathode electrolytic reduction without separating paste from grid, Pb/PbSO4 reference electrode controlled potential, sponge lead briquette". Used: CN101748277A and US 9257731. No result matched whole-plate reduction, the salvaged reference or briquetting.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/van-der-waals-cleavage-cathode-for-flame-free-workshop-reduction-of-whole-battery-plates)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-van-der-waals-cleavage-cathode-for-flame-free-workshop-reduction-of-whole-battery-plates)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-van-der-waals-cleavage-cathode-for-flame-free-workshop-reduction-of-whole-battery-plates)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Van-der-Waals-Cleavage-Cathode-for-Flame-Free-Workshop-Reduction-of-Whole-Battery-Plates.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Implementation-Guide-Van-der-Waals-Cleavage-Cathode-for-Flame-Free-Workshop-Reduction-of-Wh.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Industry-Impact-Report-Van-der-Waals-Cleavage-Cathode-for-Flame-Free-Workshop-Reduction-of-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/V45l5FB6gv56nQA92VI6EQAeBqcKTeIDkka9XOO3ydA)
- [View Implementation Guide on Arweave](https://arweave.net/EIIU_JTG1yi5kyaWfGXJDnOnBvvPvmTbo3d7c--bNzE)

**Suggested Citation:**
> Unpatentable.org (2026). *Van der Waals Cleavage Cathode for Flame-Free Workshop Reduction of Whole Battery Plates.* Defensive Publication Series.
> https://unpatentable.org/innovation/van-der-waals-cleavage-cathode-for-flame-free-workshop-reduction-of-whole-battery-plates

---

```json
{
  "domain": "Manufacturing & Robotics",
  "subdomain": "Sustainable Production",
  "published": "2026-11-29",
  "arweave_main_tx": "V45l5FB6gv56nQA92VI6EQAeBqcKTeIDkka9XOO3ydA",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "EIIU_JTG1yi5kyaWfGXJDnOnBvvPvmTbo3d7c--bNzE",
  "value_unlocked": "$38B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
