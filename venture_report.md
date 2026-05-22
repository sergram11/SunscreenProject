# Pilot-Stage Entrepreneurial Report
## A Multi-Enzyme, DNA-Repair-Based Photoprotection Venture

**Working code name:** *Helios Bioactives* (placeholder)  
**Lead asset:** T-SOD "Shield Serum" multi-enzyme topical biologic  
**Stage:** Pre-seed / pilot  
**Prepared by:** Sergey I., extending the process-design report "Production of Superoxide Dismutase in *E. coli* for use in Bioactive Sunscreen" (Ingram, 2025)  
**Document date:** May 2026

---

## Executive Summary

This report builds on a previously completed unit-operations process design for the recombinant production of TAT-fused human Cu/Zn superoxide dismutase (T-SOD) in *Escherichia coli* and expands it into a full pilot-stage venture plan. The base report demonstrated a defensible seven-step bioprocess (strain & plasmid design → fed-batch fermentation → centrifugation → high-pressure homogenization → IMAC → desalting → optional SEC → formulation) with a lab-scale cost of ≈ **$1,250/kg** of purified T-SOD and projected industrial revenue of **$9,000–99,000/kg** depending on positioning and purity (Ingram, 2025).

The venture proposed here translates that bioprocess foundation into a **multi-enzyme "Shield Serum"** platform combining SOD, catalase, glutathione peroxidase, photolyase, and cell-penetrating peptide (CPP) carriers. The platform's intellectual and competitive moat is built on three pillars:

1. **A modular bioprocess chassis** already designed for high-cell-density *E. coli* fed-batch fermentation, scalable from 10 mL Ambr® microreactors to ≥1,000 L stainless reactors.
2. **A Design–Build–Test–Learn (DBTL) loop** combining **Nuclera eProtein Discovery** cell-free expression with **MIT's open-source BoltzGen** generative protein-design model, AlphaFold3 structure prediction, and RFdiffusion enzyme scaffolding — compressing variant screening from months to days.
3. **An innovative ownership architecture** — Delaware Public Benefit Corporation (PBC) at incorporation, with a defined glide path to steward ownership via a purpose trust and an employee-ownership trust, mirroring the Patagonia / Holdfast Collective model ([Patagonia](https://www.patagonia.com/ownership/)).

The global sun-care market is **USD 12.44 B in 2024** and projected to reach **USD 15.92 B by 2030 (4.2% CAGR)** ([Grand View Research](https://www.grandviewresearch.com/industry-analysis/sun-care-products-market-report)); the US sub-market alone is **USD 15.01 B in 2024 → USD 21.44 B by 2030 at 6.1% CAGR** ([Grand View Research — US](https://www.grandviewresearch.com/industry-analysis/us-sun-care-market)). Layered onto this, US melanoma diagnoses have risen **46.6% over the past decade** ([AIM at Melanoma](https://www.aimatmelanoma.org/facts-statistics/)) and annual US treatment costs for skin cancer total **~$8.1 B** ([Skin Cancer Foundation](https://www.skincancer.org/skin-cancer-information/skin-cancer-facts/)).

The initial route to market is a **MoCRA-compliant cosmetic / cosmeceutical** path with carefully bounded "appearance-of-photoaging" claims, with a parallel exploratory IND/BLA program for stronger prevention claims (Section 15). Non-dilutive funding will anchor the first 24–36 months: NIH SBIR (Phase I $323,090 / Phase II $2,153,927; [NIH SEED](https://seed.nih.gov/small-business-funding/small-business-program-basics/understanding-sbir-sttr)), DoD warfighter-protection SBIRs, NASA spaceflight-health SBIRs, and EU EIC Accelerator (up to €2.5 M grant + €0.5–10 M equity; [EIC](https://eic.ec.europa.eu/eic-funding-opportunities/eic-accelerator_en)).

A three-year lean-scenario operating budget of **≈ $3.0 M** brings the company to a proof-of-concept human UVB-challenge study with two enzyme candidates and a prototype serum. A medium scenario of **≈ $7.5 M** finishes a 1,000-L tech-transfer to a CDMO and a full MoCRA safety dossier; an aggressive scenario of **≈ $18 M** funds two parallel formulations into Phase I dermatology trials.

---

## How to Read This Report

This report is written for three overlapping audiences: investors (pre-seed VC, biotech-focused angels, and seed funds), grant reviewers (SBIR/STTR study sections, EIC evaluators, foundation program officers), and early collaborators (CDMOs, regulatory consultants, scientific advisors, and prospective hires). The narrative is built so that any one of these readers can extract what they need without reading every page.

The document is organized as a stepwise translation of a proven bench-scale bioprocess into a company. Each of the sixteen numbered sections answers a single, scoped question, and every section closes with a **Financial considerations** block that distinguishes one-time setup costs, recurring operating expenses, scale-up capex, and regulatory-milestone costs. The financial blocks are designed to be lifted into a pro-forma model without modification.

A suggested reading order for each audience is:

- **Investors** — start with the **Executive Summary**, then **§6 (market)**, **§9 (SWOT and risk register)**, **§10 (business model and consolidated three-year budget)**, **§12 (ownership structure)**, and **§16 (IP and freedom-to-operate)**. Skim §§2–5 for technical credibility and return to the consolidated budget when stress-testing the ask.
- **Grant reviewers** — start with **§1 (base process design)**, then **§2 (multi-enzyme product concept)**, **§3 (protein design and DBTL)**, **§5 (scale-up)**, **§8 (funding strategy with target programs and award caps)**, and **§15 (regulatory pathway)**. The technical depth needed to score a Phase I or EIC Pathfinder application lives in these sections.
- **Early collaborators and hires** — start with **§2** (what the product is), **§4** (jurisdiction and timeline), **§12** (ownership and governance philosophy), **§13** (hiring plan and roles), and **§14** (sustainability commitments). These describe the kind of company a candidate would be joining.

A cross-reference convention is used throughout. References to other sections take the form "§N.x" (for example, **§5.1** refers to bioprocess scale-up). References to the underlying process-design report are written as **(Ingram, 2025)**. External citations appear as clickable inline links the first time a source is introduced; the consolidated reference list at the end of the document maps every URL to a numbered citation. **Appendix A** at the end of the report provides a glossary of every acronym and technical term used in the body of the document, intended for readers from finance, policy, or non-bioprocess engineering backgrounds.

Figures throughout the report are **prose-first**: every table and quantitative claim is accompanied by a short interpretive paragraph that explains why the number matters and what decision it should drive. This is intentional. The report is meant to be read, not skimmed for headline numbers, and the analytical sections in particular (§§6, 9, 11, 15) reward a careful pass.

Finally, three editorial decisions shape the document:

1. The company is built around **private-sector lab infrastructure** (biotech incubators such as BioLabs, LabCentral, JLABS, and Altitude Lab in Salt Lake City) and **contract research organizations**, not university wet labs or institutional core facilities. University-affiliated scientists are engaged as paid advisors or as transactional in-licensors, never as embedded co-employees. This keeps IP ownership clean, simplifies SBIR eligibility, and avoids the conflict-of-interest overhead that academic-industrial joint appointments create.
2. The lead asset is a **cosmetic** under MoCRA, with a defined optional drug-development arm. The cosmetic path is treated as the commercial spine; the drug arm is treated as a real but optional upside lever that can be activated if clinical and IP signals warrant it (see **§15** and **§11.3**).
3. The ownership architecture is **mission-locked from day one** — a Delaware Public Benefit Corporation at incorporation, with a defined glide path to steward ownership (Patagonia / Holdfast Collective model) over Years 5–10. This affects how every section is written: hiring, financing, governance, and exit options are all evaluated against the constraint that the mission cannot be sold (**§12**).

With those framing decisions in mind, the rest of the document moves from base process design (§1) outward through product concept, protein engineering, company formation, scale-up, market, customer, funding, analytical frameworks, business model, pitfalls, ownership, hiring, sustainability, regulation, and intellectual property. The two appendices (acronyms in **Appendix A**; reference list at the end) close the document.

---

## 1. Base Document and Context

### 1.1 Summary of the underlying process design

The base report (Ingram, 2025) proposes the industrial production of a **TAT-fused human Cu/Zn superoxide dismutase (T-SOD)** as a bioactive sunscreen ingredient. Solar radiation generates intracellular reactive oxygen species (ROS) that drive both photoaging and photocarcinogenesis, a risk amplified in high-altitude regions such as **Utah, which has the highest melanoma incidence in the US — 43.4 per 100,000, more than double the national average** ([Axios SLC](https://www.axios.com/local/salt-lake-city/2024/07/01/utah-melanoma-rate-skin-cancer-sun-screen); [Utah IBIS](https://ibis.utah.gov/ibisph-view/indicator/complete_profile/MelSkiDea.html)).

The base bioprocess uses a recombinant *E. coli* strain co-expressing TAT-CuZn-SOD with the yeast copper chaperone **yCCS** to drive metallation, with a literature-supported soluble yield near **80 mg SOD / g cell dry mass** under fed-batch conditions and ≥50% of total cellular protein as soluble active SOD (Ahl et al., 2004; Marisch et al., 2013). Glycerol is the carbon source, mitigating overflow metabolism (acetate accumulation) typical of glucose feeds (Kopp et al., 2018; Yao et al., 2016).

**Seven core unit operations (plus packaging) define the chassis:**

| # | Unit operation | Lab scale | Industrial scale |
|---|---|---|---|
| 1 | Strain & plasmid design (TAT–CuZn-SOD + yCCS) | Cloning, screening | Reuse |
| 2 | Fed-batch fermentation (glycerol) | Ambr® 15, 10 mL | 1,000 L+ stainless |
| 3 | Cell harvest | Benchtop microcentrifuge | Disc-stack centrifuge |
| 4 | Cell lysis | Probe sonication | Gaulin high-pressure homogenizer |
| 5 | IMAC purification (His-tag) | HisTrap cartridges | Process IMAC column |
| 6 | Desalting | HiTrap (Sephadex G-25) | Production-scale SEC / UF-DF |
| 7 | Optional SEC polishing | Analytical/semi-prep | Process SEC |
| 8 | Formulation / packaging | N/A | Cream blending, fill |

### 1.2 Anchoring economics from the base report

- **Lab-scale unit cost:** ≈ **$1,250 per kg** purified T-SOD (Ingram, 2025, Table 2).
- **Projected industrial revenue:** **$9,000–99,000 per kg** depending on purity, claim strength, and channel.
- **Target product loading:** ~300 SOD units / cm² of skin (Chen et al., 2016); 1 mg of high-purity SOD active produces ~2 g of bioactive cream.
- **Reference product economics:** if priced at parity with the SOD ingredient market, ~$10/g of cream; with brand and clinical-evidence premium, plausibly $50–100/g.
- **Target gross margin band:** **60–85%** after CDMO transfer and process maturation (consistent with high-end cosmeceuticals).
- **Pricing tiers anchored on this:**
  - "Daily wear" serum: **$60–90 per 30 mL** (mass-prestige, dermatologist channel)
  - "Pro / occupational" SKU: **$150–250 per 30 mL** (military, aviation, climbing/skiing)
  - "Clinical" SKU: **$300–500** (post-procedure, post-melanoma surveillance cohorts)

### 1.3 Existing SWOT and key risks (carried forward)

| | Strengths | Weaknesses |
|---|---|---|
| **Internal** | High value/g; favorable economics if scaled; differentiated intracellular mechanism | Downstream chromatography- and resin-intensive; multi-step purification erodes margins at low yields |
| **External** | **Opportunities**: economies of scale in fed-batch *E. coli*; rising demand for biotech-derived actives; line extensions (catalase, photolyase) | **Threats**: low-cost competing SOD suppliers; regulatory expectations for recombinant topicals; consumer education gap |

### 1.4 Financial considerations — anchor

- **Cost of goods (lab-scale, single run, 16 parameters × 3 replicates):** ~$8,600 per campaign (Ingram, 2025).
- **Cost of goods (industrial 1,000 L, optimized):** ~$1,250 per kg of purified T-SOD active.
- **Per-unit COGS of finished cream (industrial, single-enzyme baseline):** roughly **$0.60–1.50 per gram** of formulated cream once active is loaded at typical concentrations and excipients, packaging, and allocated overhead are added.
- **Anchor for subsequent sections:** at a target retail price of $60–250 per 30 mL SKU, gross margin assumptions of 65–80% appear defensible after CDMO scale-up — provided that downstream yield (IMAC + desalting cumulative) stays above ~50%. **Yield is the dominant lever**; a single 10-point downstream yield improvement is worth more to enterprise value than a 25% pricing increase.

---

## 2. New Technical Product Concept: the Multi-Enzyme "Super Serum"

### 2.1 Concept summary

The lead product, working name **"Shield Serum,"** is a topical multi-component biologic designed to:

1. **Detoxify intracellular ROS** before they damage lipids, proteins, and DNA.
2. **Directly repair UV-induced DNA lesions** (cyclobutane pyrimidine dimers, 6-4 photoproducts) before they fix mutations.
3. **Operate intracellularly** via cell-penetrating peptide (CPP) delivery so that the enzymatic activity reaches the keratinocyte cytoplasm and nucleus — not just the stratum corneum.

The product is positioned as a **complement to SPF filters, not a replacement** — the SPF layer attenuates incident UV, while Shield Serum addresses the residual damage that breaks through.

### 2.2 Composition

| Component | Function | Source preference | Rationale |
|---|---|---|---|
| **TAT–CuZn-SOD** (human) | Superoxide dismutation (O₂•⁻ → H₂O₂ + O₂) | Recombinant *E. coli* (existing chassis) | Demonstrated reduction in UVB-induced erythema and "sunburn cells" in human volunteers (Chen et al., 2016) |
| **Catalase** (human or near-human) | Decomposes H₂O₂ produced by SOD into H₂O + O₂ | Recombinant *E. coli* (platform extension) | Prevents H₂O₂ accumulation that would otherwise re-damage cells (Jesus et al., 2023) |
| **Glutathione peroxidase (GPx, selenoenzyme)** | Reduces lipid peroxides | Recombinant *Pichia* (selenocysteine handling) | Closes the antioxidant cascade; addresses lipid peroxidation in membranes |
| **Photolyase** (*Anacystis* or *Arabidopsis* CPD photolyase) | Direct light-driven repair of CPDs | Recombinant *E. coli* | ≥50% reduction in actinic keratosis lesion number when topically applied with sunscreen ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9505440/)) |
| **CPPs**: TAT, R9 (poly-arginine), Penetratin | Membrane translocation | Genetic fusion to enzyme of interest | TAT has the clinical precedent (Chen et al., 2016); R9 and Penetratin provide alternatives for FTO and immunogenicity |
| **Excipients** | Stability, feel, preservation | Standard cosmetic-grade | Hyaluronic acid, glycerol, niacinamide, vitamin E |
| **Optional add-on**: mineral UV filters (ZnO, TiO₂) | Broad-spectrum reflective SPF | OTC monograph compliant | Hybrid "drug + cosmetic" SKU for higher SPF claims |

### 2.3 Mechanistic rationale — the "intracellular pre-sunscreen"

UV photons that escape the topical SPF filter generate intracellular ROS within milliseconds. SOD intercepts the superoxide radical; catalase intercepts the H₂O₂ that SOD produces; GPx intercepts lipid peroxides; photolyase repairs the DNA lesions that ROS-independent UVB-direct damage produces. CPPs (TAT, R9) deliver these enzymes intracellularly because their native ~30-kDa size (SOD) and >50-kDa size (photolyase) prevents passive permeation across keratinocyte membranes.

This is, in effect, a **"reinforced antioxidant defense + DNA-repair patch"** delivered topically — designed for the population for whom endogenous SOD is depleted by chronic UV exposure (Hamanaka et al., 1990; Chen et al., 2016).

A more detailed mechanistic walkthrough makes the differentiation against NEOVA and other liposomal DNA-repair products explicit. UV-A photons (320–400 nm) generate intracellular reactive oxygen species (ROS) primarily through photosensitisation of endogenous chromophores such as flavins, porphyrins, and NADH; the dominant species are singlet oxygen (<sup>1</sup>O<sub>2</sub>) and superoxide (O<sub>2</sub><sup>•−</sup>). UV-B photons (280–320 nm) damage DNA both indirectly through ROS and directly by inducing cyclobutane pyrimidine dimers (CPDs) and 6–4 photoproducts. The kinetic ordering of these events matters: ROS generation occurs within picoseconds of photon absorption, ROS-mediated DNA oxidation occurs within microseconds, and direct CPD formation occurs within nanoseconds. A purely DNA-repair-based product such as Neova's photolyase-plus-endonuclease-plus-OGG1 cocktail intervenes **after** the ROS-mediated damage cascade has already propagated to membranes, lipids, and proteins; it removes the DNA lesion but does not prevent the upstream oxidative injury that simultaneously inflames the tissue and depletes endogenous antioxidant pools (Hamanaka et al., 1990).

The Shield cassette is designed to intervene at three temporally distinct points in the same minute of UV exposure. T-SOD scavenges O<sub>2</sub><sup>•−</sup> before it can dismute non-enzymatically into the more reactive hydroxyl radical (•OH) via Fenton chemistry; catalase decomposes the H<sub>2</sub>O<sub>2</sub> that SOD produces before it can diffuse to the nucleus; glutathione peroxidase (GPx) intercepts the lipid hydroperoxides that escape catalase. Photolyase and (optionally) UV-endonuclease and OGG1 then mop up the DNA lesions that still get through. This **layered, temporally-ordered cascade** is the platform's strongest mechanistic argument: each enzyme acts catalytically (one molecule processes thousands of substrate molecules), so the loaded mass of active per unit area of skin can be orders of magnitude lower than for stoichiometric small-molecule antioxidants such as vitamin C or vitamin E (Hamanaka et al., 1990; Chen et al., 2016).

The **delivery problem** is where the platform earns its second mechanistic differentiator. SOD (≈32 kDa), catalase (≈240 kDa as a tetramer), and photolyase (≈55 kDa) are all far above the ≈500 Da permeability cutoff for passive transcutaneous diffusion through the stratum corneum. Liposomal encapsulation (the Neova approach) deposits payload at the stratum corneum surface and within the upper viable epidermis, but does not actively deliver active enzyme into the cytoplasm of basal keratinocytes where the bulk of damage accumulates. Cell-penetrating peptide (CPP) fusions — the TAT peptide derived from HIV-1 Tat (Frankel & Pabo, 1988), polyarginines such as R9, or Penetratin from *Drosophila* Antennapedia — use a combination of glycosaminoglycan binding, macropinocytosis, and direct membrane translocation to deliver covalently fused enzyme cargo across plasma membranes. Chen et al. (2016) demonstrated that topical application of TAT-SOD reduced UV-B-induced erythema and "sunburn cell" counts in human volunteers, establishing both clinical precedent and a delivery mechanism that does not rely on liposomes for the antioxidant arm of the cascade. The cassette therefore uses **two complementary delivery strategies in one product**: CPP fusions for the antioxidant enzymes (which need cytoplasmic access) and liposomal encapsulation for the DNA-repair enzymes (which need nuclear or perinuclear access and benefit from the chaperoned, vesicular trafficking liposomes provide).

The cassette is therefore not three or four independent ingredients in one cream; it is an engineered, kinetically-matched system in which each enzyme is chosen to handle the substrate that the previous enzyme produces. That property is what justifies a multi-enzyme product against the obvious objection that a single, well-chosen enzyme would be cheaper and simpler to develop.

### 2.4 Key collaborators (pre-seed → seed)

- **Independent photobiology and dermatology advisors**: senior scientists from the melanin-biology lineage of the Fisher group (MGH) and the UV-immunology lineage of the Kripke/Ananthaswamy legacy (MD Anderson), engaged as paid scientific advisors rather than institutional collaborators. Outreach to these individuals is through their consulting practices, conferences (SID, AAD), and dermatology-startup networks.
- **Cohort-access partnerships**: NCI-designated Skin Cancer SPORE sites (Yale, Penn, UCSF) and independent dermatology trial networks, accessed through fee-for-service clinical-research agreements rather than co-employment or shared-lab arrangements.
- **Formulation scientists**: contract topical-biologic formulators (e.g., **Curia, Ascendia, Quotient**); CDMOs experienced with peptide / enzyme topicals.
- **Private dermatology research networks in the Intermountain West** — independent dermatologists and dermatopathology groups in Utah and surrounding states, engaged through paid clinical-advisory agreements rather than university partnerships. Utah's anomalously high melanoma incidence (43.4 per 100,000) makes it a natural site for early human studies, regardless of academic affiliation.

### 2.5 Financial considerations — Section 2

| Cost driver | One-time setup | Recurring (annual, pilot) |
|---|---|---|
| Protein engineering & gene synthesis (5–10 constructs per enzyme × 4 enzymes) | $20–40 K (gene synthesis at ~$0.10–0.20/bp; ~$500–2,000/construct) | $30–80 K |
| CPP peptide synthesis & fusion validation | $15–30 K | $20–40 K |
| In vitro ROS assays (DCFH-DA, lipid peroxidation, comet assay for DNA) | $10 K (assay setup) | $30–60 K |
| DNA-repair assays (CPD ELISA, dot blot, host-cell reactivation) | $15 K | $20–40 K |
| Early formulation R&D (3 prototype matrices × 6 actives) | $25 K (formulation labware) | $50–100 K (CRO formulation, stability) |
| **Section 2 subtotal** | **$85–125 K one-time** | **$150–320 K recurring** |

**Major assumptions:** discovery work conducted approximately 70% in-house at a private biotech co-working wet lab (e.g., BioLabs, LabCentral-style facility, or a regional equivalent such as Altitude Lab in Salt Lake City or Bioscience & Technology Business Center models), with the remaining 30% executed via contract research organizations (CROs). The plan is explicitly built around private-sector lab infrastructure and avoids any reliance on university wet labs, core facilities, or institutional tech-transfer offices. Staffing implied: 1 protein engineer (FTE), 1 formulation/assay scientist (FTE), 0.5 FTE bioinformatics support.

---

## 3. Protein Design and Optimization — Nuclera + AI Closed-Loop DBTL

This is the **single highest-leverage** scientific investment of the pilot stage. The reason: every $1 spent here compresses months of downstream work and is directly defensible to SBIR reviewers and deep-tech VCs.

### 3.1 Nuclera eProtein Discovery

Nuclera's eProtein Discovery system is a benchtop platform combining **digital microfluidics (DMF / electrowetting-on-dielectric)** with **cell-free protein synthesis (CFPS)** ([Nuclera technology](https://www.nuclera.com/technology/); [Nuclera system](https://www.nuclera.com/system/)).

- **Throughput**: 192 conditions per cartridge (24 DNA constructs × 8 reagent blends × 2 additives) for soluble proteins, or 88 conditions for membrane proteins ([Nuclera software](https://www.nuclera.com/system/software/)).
- **Turnaround**: ~24 h to ranked construct selection; ~48 h DNA → assay-ready protein at µg–mg scale.
- **Range**: 18 kDa to 300 kDa — well-matched to our enzyme palette (SOD ~32 kDa, catalase ~60 kDa, photolyase ~55 kDa).
- **Recent expansion**: 2025 membrane-protein workflow opens optional ABCB5 or melanocyte-receptor work ([Nuclera press release](https://www.nuclera.com/nuclera-expands-eprotein-discovery-with-new-membrane-protein-workflow/)).
- **Access model**: capital instrument + consumable cartridges (academic and commercial pricing via direct inquiry — list pricing not public).

**Workflow specific to this program:**

1. **Design** ~50–100 enzyme + CPP-fusion variants per enzyme class (SOD, catalase, photolyase). Each design specifies a starting scaffold (e.g., human Cu/Zn-SOD UniProt P00441; *A. niger* catalase; *Anacystis nidulans* photolyase), an N- or C-terminal CPP fusion (TAT, R9, Penetratin) with a chosen linker (rigid EAAAK or flexible GGGGS, length 5–20 residues), and an active-site preservation constraint encoded as positional residue locks for BoltzGen and as design hot-spots for RFdiffusion enzyme scaffolding.
2. **Express** all variants on Nuclera in parallel; score for expression yield, solubility, and basic activity (e.g., colorimetric SOD assay using xanthine/xanthine oxidase or pyrogallol auto-oxidation, H₂O₂ decomposition rate at 240 nm for catalase, CPD photoreversal monitored by either oligo-substrate UV absorbance loss or a host-cell-reactivation reporter for photolyase).
3. **Rank** top 5–10 per class within 1 week, using a composite score that weights specific activity, soluble titer, thermal melting temperature (T<sub>m</sub> via differential scanning fluorimetry), and predicted immunogenicity (NetMHCIIpan and IEDB consensus on linker- and CPP-spanning epitopes).
4. **Reformat** top variants into the existing pET *E. coli* fed-batch chassis from the base report — leveraging the strain, plasmid, and metallation work already done for T-SOD.

### 3.2 AI-driven protein design — BoltzGen, AlphaFold3, RFdiffusion

The DBTL loop is closed in silico using openly available state-of-the-art tools:

| Tool | Origin | Role in workflow | Licensing |
|---|---|---|---|
| **BoltzGen** | MIT, Oct 2025 | Generative all-atom design of CPP variants, enzyme-CPP linkers, peptide binders; design specification language for active-site preservation ([MIT News](https://news.mit.edu/2025/mit-scientists-debut-generative-ai-model-that-could-create-molecules-addressing-hard-to-treat-diseases-1125); [MIT JCLINIC](https://jclinic.mit.edu/boltzgen/)) | **Open source, MIT license** — commercial use unrestricted |
| **Boltz-2** | MIT | Protein-ligand binding affinity prediction (e.g., enzyme-substrate, enzyme-cofactor) | Open source |
| **AlphaFold3** | DeepMind | High-accuracy structure prediction of fusion constructs and complexes with cofactors / DNA substrate ([PMC review](https://pmc.ncbi.nlm.nih.gov/articles/PMC11788754/)) | Server access free for non-commercial; commercial requires Google license |
| **RFdiffusion** | Baker Lab, UW | De novo scaffolding for stabilized enzyme topologies, oligomer design, and topology-constrained variants ([Baker Lab](https://www.bakerlab.org/2023/07/11/diffusion-model-for-protein-design/)) | Open source |
| **ESM3 / ESM2** | EvolutionaryScale / Meta | Sequence-based variant scoring, mutation effect prediction | ESM2 fully open; ESM3 API-tiered |

**DBTL cycle, end-to-end:**

1. **Design (in silico)** — propose 100–500 variants per enzyme target preserving catalytic residues (Cu/Zn coordination for SOD; FAD/MTHF cofactor pocket for photolyase) while improving stability, solubility, aggregation propensity, and immunogenicity (IEDB-screened).
2. **Prioritize** — rank by AlphaFold3 confidence, BoltzGen folding score, predicted ΔΔG of unfolding, and aggregation propensity (e.g., AGGRESCAN3D).
3. **Build & express** — synthesize top 24 designs per round; express on Nuclera within 48 h.
4. **Test** — biophysical (CD, DSF, SEC-MALS) + functional (SOD activity, CPD photoreversal, cell-uptake) assays.
5. **Learn** — feed results back into AI prioritization weights; identify systematic biases; iterate.

**Cycle time target:** **~3 weeks per DBTL cycle**, vs. 3–6 months for a traditional clone-and-purify approach.

### 3.3 Compute and infrastructure

| Resource | Estimated cost |
|---|---|
| Cloud compute (AWS/GCP A100 × 1, on-demand or via Rowan/Modal) | $200–800 per design campaign (1,000 designs) |
| Local workstation with RTX 6000 Ada / A100 | $15–30 K (one-time) |
| Bioinformatics SaaS subscriptions (PyMOL, Schrödinger optional) | $5–15 K per year |
| Nuclera instrument lease/access | List price not public; budget **$150–300 K/year** as a working assumption for full access or **$50–80 K** per campaign via shared facility |
| Nuclera consumables (cartridges + reagents) | $1–3 K per cartridge (industry working estimate) × 20–40 cartridges/year = **$20–120 K/year** |

### 3.4 Key collaborators

- **Computational protein-design consultants**: senior alumni and current researchers from leading protein-design groups (Baker Lab lineage, AlQuraishi group, Huang group, etc.), engaged as paid consultants or scientific advisors. If an STTR award materially requires an academic-PI partnership, that PI is contracted as the nonprofit subaward holder rather than as an embedded collaborator.
- **Nuclera (Cambridge, UK + Boston)** as platform partner — direct sales engineering and co-marketing potential.
- **CROs** for biophysical and functional QC: Creative BioMart, GenScript, Twist Biosciences (gene synthesis), Aragen, IPM Biotech (enzyme activity).

### 3.5 Financial considerations — Section 3

| Cost driver | One-time setup | Recurring (annual, pilot) |
|---|---|---|
| AI compute (cloud + workstations) | $20–30 K | $10–25 K |
| Nuclera access (subscription / shared facility / capital) | $0–250 K (depends on model) | $80–250 K |
| Gene synthesis (Twist / IDT) | – | $40–80 K |
| Biophysical / functional QC (CD, DSF, SEC-MALS, activity assays) | $15 K (assay setup) | $40–80 K |
| Computational scientist (0.5 FTE pre-seed → 1 FTE seed) | – | $80–140 K loaded |
| **Section 3 subtotal** | **$35–280 K one-time** | **$250–575 K recurring** |

**Note on Nuclera capital decision:** at a list system price commonly cited in the $250–400 K range and ~$1–3 K/cartridge consumables, full ownership becomes economic when running >25 cartridges/year. Below that, shared-facility access via a university or contract user is more capital-efficient.

---

## 4. Company Formation and Early Pilot-Product Development

### 4.1 Jurisdiction and entity choice

| Option | Pros | Cons | Recommendation |
|---|---|---|---|
| **Delaware C-corp** | VC-standard; clean SBIR eligibility; broad investor familiarity | Generic legal default; no explicit mission lock-in | Acceptable, but PBC is preferred for mission alignment |
| **Delaware PBC** ([§362](https://delcode.delaware.gov/title8/c001/sc15/)) | Mission anchored in charter; directors balance public benefit + stockholder interests; SBIR-eligible; VC-compatible (Kickstarter, Amalgamated, King Arthur Baking are PBCs) | Slightly higher governance complexity; some VCs require education | **Primary recommendation** |
| **California Benefit Corp** | Similar to DE PBC; founder-state alignment if relocating | Less VC-standard than DE; multi-state filing if HQ elsewhere | Secondary option |
| **EU SE / GmbH / SAS** | Direct access to EU grants (EIC, Horizon); easier EU staff | **SBIR ineligible** (must be US-owned for-profit, primarily US-performance); investor pool narrower | Use only as a **subsidiary** of the US PBC for EU operations |
| **501(c)(3) nonprofit** | Mission credibility; access to NIH R-series grants | **Cannot be SBIR applicant** — can only be a subcontractor / STTR research-institution partner; cannot accept equity capital | Not the first-step entity |

**Recommended structure for the pre-seed stage:**

```
Helios Bioactives PBC (Delaware) — main operating entity
  ├── 100% subsidiary: Helios Bioactives Europe (Germany GmbH or Netherlands BV) — EU operations, EIC eligibility
  └── Allied: Helios Skin Health Foundation — 501(c)(3) for educational programs (high-altitude communities, pilots, veterans); arms-length
```

**Why PBC over plain C-corp:** the venture has both clear public-health value (skin cancer prevention in high-risk populations) and is built on potential employee-ownership commitments. The PBC charter language is easy to write, costs nothing additional at filing, and locks in a defensible answer to mission-drift questions from later-stage investors. Delaware PBC retains full compatibility with conventional VC term sheets ([AALS PBC Guidebook](https://clinical.aals.org/wp-content/uploads/sites/3/2021/05/43390912-13.pdf)).

**Why SBIR-eligibility constraints matter at incorporation:**

- SBIR requires for-profit US small business (≤500 employees), >50% owned by US individuals or US small businesses, principal performance in the US, and PI primarily employed by the company ([SBIR.gov](https://www.sbir.gov/tutorials/program-basics/tutorial-2)).
- Subcontracting cap: ≤33% of Phase I, ≤50% of Phase II ([SBIR.gov tutorial](https://www.sbir.gov/tutorials/preparing-proposal/tutorial-4)).
- **STTR** requires a US nonprofit research institution doing ≥30% of work, with the applicant doing ≥40%. Because the company is structured to operate in private labs, STTR partnerships are treated as **opportunistic, not foundational** — used only when a specific principal investigator at a nonprofit (academic medical center, independent research institute, or federal lab) has a uniquely complementary asset (e.g., a CPD-quantitation assay, a humanized-skin model, or a melanoma cohort). The default funding channel is SBIR (no academic partner required).

### 4.2 Technical milestones — 0–24 months

| Month | Milestone | Decision gate |
|---|---|---|
| 0–3 | Entity formed; founder team & advisors signed; SBIR Phase I drafted | Go/no-go on Phase I submission |
| 3–6 | Construct design (Section 3) for SOD-CPP, catalase-CPP, photolyase-CPP variants; gene synthesis ordered | First 24 constructs in hand |
| 6–9 | Nuclera DBTL Round 1 + Round 2; top variants identified per enzyme class | Lead per class chosen |
| 9–12 | *E. coli* fed-batch validation of top variant in 1–10 L; pilot purification (IMAC + desalt) | ≥50 mg purified active per L culture |
| 12–15 | In vitro efficacy panel (ROS scavenging, CPD repair, keratinocyte uptake) | Composite activity ≥ 2× monotherapy |
| 15–18 | Formulation prototyping (3 vehicles × 4 active combinations); accelerated stability (40°C/75% RH, 4 weeks) | ≥3 months ICH-compatible stability projected |
| 18–22 | Pilot irritation/sensitization study (HRIPT, ~50 panelists, $20–40 K) | No irritation signal |
| 22–24 | **Pilot UVB-challenge study**, n=10–20 (Chen et al. 2016 design as template) | ≥30% reduction in erythema or sunburn cells vs. vehicle |

### 4.3 Business milestones

| Month | Milestone |
|---|---|
| 0 | Incorporation; founder restricted-stock grants with 4-year vest, 1-year cliff |
| 0–3 | 15% pre-money option pool reserved; first 3 advisors signed (Section 13) |
| 3–6 | First non-dilutive grant submitted (NIH SBIR / NSF SBIR / DoD MTEC) |
| 6–12 | First friends-and-family / angel SAFE: $250–750 K |
| 12–18 | SBIR Phase I award (if successful, 6–9 months from submission) |
| 18–24 | Seed round opened: $2–5 M post-money, target Q3-Q4 of year 2 |

### 4.4 Key collaborators

- **Independent clinical investigators and contract clinical-research organizations** for human studies: groups such as Stephens & Associates (Dallas, TX), Kindred Biosciences-affiliated dermatology CROs, and independent dermatology-research practices in the Intermountain West.
- **In-licensing channels** for plasmids, expression vectors, and any third-party IP: commercial repositories (Addgene for non-exclusive academic plasmids, AcceGen, GenScript, Twist Biopharma) and direct license deals with patent holders — not institutional tech-transfer offices.
- **Regulatory consultants**: e.g., NDA Partners, IQVIA Cosmetics & OTC, Knoell, ToxStrategies.

### 4.5 Financial considerations — Section 4

| Item | One-time | Recurring (Year 1) |
|---|---|---|
| Legal & incorporation (Delaware PBC, bylaws, founder agreements, IP assignments) | $8–20 K | $25–60 K (general counsel retainer) |
| Initial lab access (private biotech incubator: BioLabs, LabCentral, Altitude Lab, JLABS, or similar) | $0–10 K | $40–120 K (bench + equipment-share + utilities) |
| Advisory equity (3 advisors × 0.25–0.5%) | – | – (equity only) |
| Regulatory consulting (cosmetic + future drug planning) | $5–15 K | $40–80 K |
| Founder & PI cash compensation (sub-market pre-seed) | – | $120–180 K combined (1 FT founder + 0.5 FT clinical/advisor) |
| **Section 4 subtotal** | **$13–45 K one-time** | **$225–440 K recurring (Year 1 pre-seed)** |

---

## 5. Scaling Section

### 5.1 Bioprocess scale-up: lab → pilot → industrial

The base report already lays out the lab-to-1,000-L logic; this section extends it with venture-grade detail.

**Stage A — Lab (10 mL → 1 L)**

- **Equipment**: Ambr® 15 (10 mL × 24–48 parallel) for strain & condition screening; Sartorius BIOSTAT B or Eppendorf BioFlo 320 for single-vessel 1 L runs.
- **Aim**: lock down inducer concentration, glycerol feed profile, dissolved-O₂ setpoint, and metal supplementation (3 mM Cu, 30 µM Zn baseline; titrate to maximize yCCS-mediated metallation).
- **Cost**: $200 K capex (Ambr®) + $50 K (1 L vessel) one-time; $50–200 USD per Ambr® plate run.

**Stage B — Pilot (10 L → 100 L)**

- **Equipment**: Single-use stirred-tank pilot reactor (Sartorius BIOSTAT STR / Cytiva XDR) — avoids stainless capex and cleaning validation overhead.
- **Aim**: prove scale-up correlation (kLa, P/V, vvm) from Stage A; first GLP-like quality lot for stability/preclinical.
- **Approach**: outsource to a contract pilot facility (e.g., Lonza, Fujifilm Diosynth, Curia, KBI Biopharma) at **$50–150 K per process-development campaign** + **$150–500 K per cGMP pilot run** ([Mordor Intelligence](https://www.mordorintelligence.com/industry-reports/gmp-protein-e-coli-contract-manufacturing-market)).
- **Decision**: in-house pilot vs. CDMO — for a pre-seed/seed company, **CDMO is decisively cheaper** until ~$5 M+ in annual fermentation spend.

**Stage C — Industrial (500 L → 2,000 L)**

- **Equipment**: cGMP stainless or large single-use STR.
- **Aim**: cGMP commercial-supply readiness; lots of ≥100 g purified active per batch.
- **Cost**: $500 K–$2 M per cGMP batch; long-term supply agreement on $/g basis (Mordor Intelligence, 2025).

The scale-up logic deserves explicit framing because it is where most pre-seed biotech ventures lose ground unnecessarily. The transition from Ambr® 15 microreactors to 1 L bench fermenters to 100 L pilot vessels to 1,000–2,000 L commercial reactors is governed not by absolute volume but by the **conservation of two engineering parameters** that determine whether a process behaves the same at scale: the **volumetric oxygen-transfer coefficient k<sub>L</sub>a** and the **specific power input per unit volume P/V**. *E. coli* fed-batch fermentations at the target cell density of 80–120 g dry-cell-mass per litre require k<sub>L</sub>a values in the 400–800 h<sup>−1</sup> range; matching that across scales requires that impeller geometry, sparger design, and gas-flow rate be co-optimised at each step. The plan therefore commits to **k<sub>L</sub>a-matched scale-up** rather than simply ratio-matched volume increases, and budgets one process-development campaign at each scale-transition gate to confirm that titre, soluble-protein fraction, and downstream-yield are preserved.

Two specific scale-up risks deserve to be named directly. The first is **acetate accumulation**: even with glycerol as the carbon source, oxygen-limited regions of large reactors can shift *E. coli* metabolism toward overflow and acetate excretion, which depresses both growth rate and recombinant-protein yield. The mitigation is a combination of pure-oxygen enrichment, exponential glycerol feed control tied to dissolved-oxygen signal, and a back-pressure-managed reactor at 0.5–1.0 bar gauge. The second is **inclusion-body formation**: at high induction strengths the TAT-fused SOD can mis-fold into insoluble aggregates, particularly if the yCCS chaperone is rate-limiting. The mitigation is a two-stage induction protocol (low-temperature post-induction at 20–25 °C; reduced IPTG concentration to 50–100 µM) plus co-titration of copper sulphate to keep the SOD active site saturated as expression ramps. Both mitigations are explicit deliverables of the Stage A process-development campaign and are not optional at Stage B or C.

The downstream-purification scale-up has its own characteristic failure mode. Step yields of 80–85% are typical for a single IMAC step; cumulative downstream yield (lysis + clarification + IMAC + desalting + optional SEC) commonly drops to 40–55% by Stage C unless the train is actively engineered. The base report (Ingram, 2025) sized capacity assuming a 50% cumulative downstream yield; every five-point improvement above that threshold translates into a roughly 8–10% reduction in cost-per-kg of active. Three downstream interventions are pre-budgeted: **continuous chromatography** (BioSMB or ÄKTA PCC, reducing resin volume 60–80% by sequencing multiple smaller columns through breakthrough cycles), **single-pass tangential flow filtration (SPTFF)** to replace bench-style desalting with a connected, lower-yield-loss step, and an **engineered tag-removal strategy** (SUMO protease cleavage, or self-cleaving intein tags) that eliminates the residual His-tag and improves immunogenicity profile without an extra protease-treatment step.

**Bottlenecks and improvements:**

| Bottleneck | Pilot fix | Commercial fix |
|---|---|---|
| **Oxygen transfer (kLa)** in high-cell-density fed-batch | Pure-O₂ enrichment, backpressure, optimized impeller geometry | Larger vessel with multiple impellers; on-line OUR control |
| **Acetate overflow** | Glycerol feed (already chosen); pyruvate-buffered medium if needed | Same; combined with mass-spec-monitored feed |
| **IMAC resin cost & cycle life** | Run resin to 30–50 cycles with CIP; choose Ni Sepharose Excel ($572/25 mL → $8,613/L list; [Sigma-Aldrich](https://www.sigmaaldrich.com/US/en/product/sigma/ge17371201)) | Move to **continuous chromatography** (BioSMB, ÄKTA PCC) to reduce resin volume by 60–80% |
| **Buffer & water consumption** | Single-pass tangential flow filtration (SPTFF) for desalting | Connected continuous downstream train |
| **Activity loss during purification** | Cold-chain throughout; consider hydrophobic interaction or affinity tag-removal alternatives | Engineered tags that release without protease (SUMO, intein) |

### 5.2 Product and portfolio scaling

The platform deliberately reuses one bioprocess chassis for multiple SKUs:

| SKU | Active blend | Target user | Price band |
|---|---|---|---|
| **Shield Daily** | TAT-SOD + catalase, low-load | Mass-prestige, dermatologist channel | $60–90 / 30 mL |
| **Shield Pro** | TAT-SOD + catalase + photolyase + mineral SPF | Aviation, military, climbing, skiing | $150–250 / 30 mL |
| **Shield Repair** | TAT-SOD + catalase + photolyase, high-load | Post-procedure, post-cancer surveillance | $300–500 / 30 mL |
| **Shield Eye** | TAT-SOD + GPx | Periorbital / fragile skin | $80–120 / 15 mL |
| **Shield Lip** | TAT-SOD + photolyase | Lip cancer prevention (high-UV regions) | $30–50 / 5 mL |
| **Shield Space** (research partnership) | Reinforced photolyase + DNA-repair-targeted | NASA/ESA partnership, EVA pre-flight prep | Custom |

A single 1,000 L fermentation campaign producing ~80 g purified TAT-SOD active supports **~160 kg of finished cream** at typical loading — enough for tens of thousands of 30 mL SKUs.

### 5.3 Organizational scaling

| Stage | Headcount | Composition |
|---|---|---|
| **Pre-seed** (0–18 mo) | 3–5 | 2 founders, 1 protein engineer, 0.5 formulation, 0.5 regulatory consultant |
| **Seed** (18–36 mo) | 8–12 | Add Head of Bioprocess, CSO (or fractional), Regulatory Director (part-time → FTE), QA lead, brand/BD lead |
| **Series A** (36–60 mo) | 20–35 | Add Head of Clinical (UVB-challenge studies), Head of Manufacturing (CDMO mgmt), VP Commercial, expanded R&D |

### 5.4 Key collaborators

- **CDMOs**: Lonza, Fujifilm Diosynth, KBI Biopharma, Curia, BiOptio, AGC Biologics — for pilot through clinical supply.
- **Resin & consumable suppliers**: Cytiva (Ni Sepharose Excel; long-standing relationship preferable for resin lifetime data), Bio-Rad, Tosoh, Repligen (continuous chromatography).
- **Sustainable feedstock**: biodiesel waste-glycerol suppliers (regional refiners; see Section 14).
- **Clinical scale-up**: dermatology clinics and hospitals for site-of-use real-world data.

### 5.5 Financial considerations — Section 5

| Stage | Capex (one-time) | Opex / batch | Annual fermentation spend |
|---|---|---|---|
| Lab (1 L) | $50–250 K | $200–1,000 / run | $20–60 K |
| Pilot (CDMO, 10–100 L) | $0 (outsourced) | $50–150 K (PD); $150–500 K (cGMP) | $300–800 K |
| Industrial (CDMO, 500–2,000 L) | $0 (outsourced) | $500 K–$2 M / cGMP batch | $1.5–5 M (running 3–5 batches/year at launch) |

**Sensitivity at industrial scale** (~$1,250/kg base case):

- 10% IMAC resin cost reduction → ~3% reduction in cost-per-kg
- 20% increase in fed-batch titer → ~16% reduction in cost-per-kg
- 30% process-mass-intensity reduction (water/buffer optimization) → ~7% reduction in cost-per-kg
- **Yield (cumulative downstream)**: 10-point improvement (e.g., 50% → 60%) → ~17% reduction in cost-per-kg

Yield improvements are by far the most valuable scaling lever — confirming the centrality of Section 3 work.

---

## 6. Industry Landscape and Market Analysis

### 6.1 Sun-care and dermato-cosmetic markets

- **Global sun-care market**: USD **12.44 B (2024)** → **15.92 B (2030)** at **4.2% CAGR** ([Grand View Research](https://www.grandviewresearch.com/industry-analysis/sun-care-products-market-report)).
- **US sun-care sub-market**: USD **15.01 B (2024)** → **21.44 B (2030)** at **6.1% CAGR** ([Grand View Research — US](https://www.grandviewresearch.com/industry-analysis/us-sun-care-market)).
- **US mineral-sunscreen sub-segment**: **11.9% CAGR** ([Market.us](https://market.us/report/us-mineral-sunscreen-market/)) — fastest-growing slice and the most plausible co-formulation slot for Shield Serum.
- **Broader US skincare**: USD **23.99 B (2025)** → **30.42 B (2032)** ([Fortune Business Insights](https://www.fortunebusinessinsights.com/skin-care-market-102544)).
- **Global cosmetics market**: USD **354.68 B (2025)** → **644.17 B (2034)** at **6.97% CAGR** ([Fortune Business Insights](https://www.fortunebusinessinsights.com/cosmetics-market-102614)).

**Demand drivers:**

1. **Rising melanoma incidence** — US invasive diagnoses up **46.6%** over the last decade ([AIM at Melanoma](https://www.aimatmelanoma.org/facts-statistics/)).
2. **Regulatory scrutiny of chemical filters** — oxybenzone/octinoxate cytotoxicity, endocrine disruption, and reef-damage concerns are pushing mineral and "active biology" alternatives (Ruszkiewicz et al., 2017).
3. **Clean-beauty / biotech-derived actives** — Grand View tracks a dedicated, fast-growing clean-beauty segment ([Grand View Research](https://www.grandviewresearch.com/industry-analysis/clean-beauty-market-report)); European bio-cosmetic patent filings **doubled in 5 years** ([Life Sciences IP Review](https://www.lifesciencesipreview.com/europe/patent-applications-for-bio-cosmetics-double-in-five-years)).
4. **Demographic**: aging populations (US, EU, Japan) value visible photoaging mitigation.

### 6.2 Competing products and approaches

The competitive landscape for enzymatic and DNA-repair photoprotection has matured over the last decade and now contains a small number of serious incumbents alongside the much larger, mechanistically simpler universe of conventional sunscreens and antioxidant cosmetics. The table below summarises the five competitor categories that matter for Shield Serum positioning, and the paragraphs that follow it provide a deeper read on the single most strategically important incumbent — NEOVA SmartSkincare — because Neova has been the most coherent attempt to commercialise DNA-repair-enzyme topicals to date and is the most direct conceptual peer to the Shield platform.

| Category | Examples | Where Shield Serum differentiates |
|---|---|---|
| **Conventional UV filters** (chemical + mineral) | EltaMD, La Roche-Posay, Supergoop, Blue Lizard, Australian Gold | Shield is a **complement, not a replacement**; co-formulation or layering positioning |
| **Antioxidant cosmetics** (vit C/E, ferulic acid, niacinamide, botanicals) | SkinCeuticals C E Ferulic, Drunk Elephant, Paula's Choice | Shield delivers **catalytic enzymes intracellularly** — turnover ratio far exceeds stoichiometric small molecules |
| **Enzyme- / DNA-repair-based sunscreens** | ISDIN Eryfotona Actinica (photolyase + UV filters); Heliocare 360; **NEOVA SmartSkincare DNA Damage Control + DNA Repair lines** | Shield combines **photolyase + multi-enzyme antioxidant cascade + CPP delivery**, not just one enzyme; intracellular delivery via CPPs vs. liposomal surface deposition |
| **MC1R agonists / UV-independent pigmentation** | Clinuvel Scenesse (afamelanotide, approved for EPP); MGH SIK inhibitors (preclinical) | Different mechanism (induced pigmentation vs. repair); potential **combination partner**, not direct substitute |
| **Topical retinoids & antioxidants pipeline** | Tretinoin generics; vitamin C derivatives | Shield is enzymatic and acts upstream of damage; different time-action |

#### 6.2.1 Deep dive — NEOVA SmartSkincare

NEOVA SmartSkincare is the most direct and instructive competitor in the DNA-repair photoprotection space. Neova originated as a clinical-channel brand of PhotoMedex (Nasdaq: PHMD) and was patented in 2016 by the United States Patent Office for the formulas underlying its DNA Cofactor and DNA Damage Control sunscreens ([NEOVA Our Story](https://www.neova.com/pages/our-story)). The brand positions itself as a "research and scientific-discovery brand dedicated to all conditions caused by photodamage and photoaging," and its claims library explicitly includes treatment, prevention, and repair of photodamaged skin. Independent retail data from 2012 showed more than one million units of a single SKU — DNA Damage Control SILC SHEER 2.0 SPF 40 — sold through US physician dispense channels, with documented MSRPs around $45 per 2.5 oz ([BioSpace](https://www.biospace.com/photomedex-inc-release-over-one-million-neova-dna-damage-control-silc-sheer-sold)). This is empirical evidence that a serious, MD-channel DNA-repair sunscreen brand can scale into seven-figure SKU sales, which directly de-risks the Shield commercial thesis.

**Technology stack.** Neova's product line is built on three liposome-encapsulated DNA-repair enzymes, each targeting a distinct UV-induced lesion class:

1. **Photolysomes** — liposome-encapsulated **photolyase** derived from a plankton source. Photolyase directly reverses cyclobutane pyrimidine dimers (CPDs) when activated by visible light, and is the most clinically-validated DNA-repair enzyme in topical use ([SILC SHEER 2.0 product page](https://www.neova.com/products/silc-sheer-2-0)).
2. **Endosomes** — liposome-encapsulated extract from *Micrococcus luteus* containing **UV-endonuclease**, which incises CPD-containing DNA strands and initiates nucleotide excision repair ([SILC SHEER 2.0 product page](https://www.neova.com/products/silc-sheer-2-0)).
3. **DNA Repair Mitosomes** — liposome-encapsulated **OGG1** (8-oxoguanine DNA glycosylase 1) from *Arabidopsis thaliana*, which removes 8-oxoguanine lesions arising from oxidative DNA damage ([Crème de la Copper fact sheet](https://www.dermacaredirect.co.uk/skin/frontend/default/dermacare/pdf/neova-creme-copper-fact-sheet.pdf)).

These three enzymes are layered on top of a separate proprietary **Copper Peptide Complex** chemistry and "intense antioxidant" small molecules, and are delivered to skin in passive liposomal form ([Copper Peptide Complex line](https://www.neova.com/collections/copper-peptide-complex)). A 2019 review of DNA-repair enzymes in skincare confirmed that the same three-enzyme cocktail (photolyase + UV-endonuclease + OGG1, all liposome-encapsulated) achieved a 12–17% reduction in CPDs and 8-oxoguanine, respectively, versus sunscreen alone, and a separate trial documented a significant reduction in crow's-feet lines after four weeks of twice-daily application ([PMC review](https://pmc.ncbi.nlm.nih.gov/articles/PMC6718248/)).

**Product line.** Neova's current catalog (sampled from neova.com) is wider than commonly assumed and falls into three families:

| Neova family | Representative SKUs | Approximate price (USD) | Active ingredients (claimed) |
|---|---|---|---|
| **DNA Damage Control SPF** | SILC SHEER 2.0 SPF 40; Active SPF; Everyday SPF; Body SPF | $45–60 / 2–3 oz | DNA-repair enzymes (photolyase + UV-endonuclease in some SKUs), zinc oxide + titanium dioxide, organic UV filters in some SKUs |
| **DNA Repair (non-SPF treatments)** | DNA Total Repair; Night Therapy; Crème de la Copper; Body Repair; Super Eye Lift Serum; Illuminating Eye Serum; Ultimate Redness Relief | $65–140 per SKU | DNA-repair enzymes + Copper Peptide Complex + antioxidants |
| **Copper Peptide Complex only** | Cu3 Lip Repair; Cu3 Tissue Repair; Power Defense; Clear Relief | $38–120 per SKU | Copper Peptide Complex (no DNA-repair enzymes claimed) |

This catalog matters because it shows two things. First, Neova has successfully built a multi-SKU portfolio across SPF, treatment, eye, lip, and body segments — the same SKU architecture Shield Serum proposes (Daily, Pro, Repair, Eye, Lip, Space). Second, Neova's price points (roughly $45–140) cluster below the Shield Pro / Repair tier ($150–500) but above the conventional sunscreen tier, validating the existence of a premium clinical-channel band into which Shield is being launched.

**Shield Serum vs. Neova: a head-to-head comparison.**

| Dimension | NEOVA SmartSkincare | Shield Serum (Helios Bioactives) |
|---|---|---|
| **Enzyme cassette** | Photolyase + UV-endonuclease + OGG1 (three DNA-repair enzymes) | T-SOD + catalase + GPx + photolyase + (optional) UV-endonuclease + OGG1 (multi-enzyme antioxidant **plus** DNA-repair cascade) |
| **Mechanism of action** | DNA-lesion removal after damage has occurred; ROS-scavenging is delegated to small-molecule antioxidants | **Upstream ROS neutralization (SOD/CAT/GPx) plus downstream DNA repair (photolyase/endo/OGG1)** — covers both pre-damage and post-damage steps in the same product |
| **Delivery system** | Passive liposomal encapsulation; payload deposited at or near the stratum corneum | **Cell-penetrating peptide (CPP) fusions** (TAT, R9, Penetratin) drive enzymes into living keratinocytes intracellularly; complementary liposomal carriers for the DNA-repair enzymes |
| **Source of enzymes** | Plant, microbial, and plankton extracts (Arabidopsis OGG1, Micrococcus UV-endonuclease, plankton photolyase) — generally not human, may carry immunogenicity and lot-variability risk | Recombinant **human or near-human** sequences (human Cu/Zn-SOD; human or codon-optimized catalase, GPx) plus the same well-characterised plant/microbial DNA-repair enzymes for compatibility |
| **Manufacturing** | Likely sourced extracts and licensed cosmetic raw materials | Fully **vertically integrated** recombinant *E. coli* and *Pichia* expression with $1,250/kg lab-scale cost; CDMO-transferable bioprocess (Ingram, 2025) |
| **IP basis** | US patent protection (2016) on DNA Cofactor + DNA Damage Control formulas; specific patent numbers not published in marketing copy | Process patents on chaperone-coexpressed metallation; combination patents on CPP–enzyme–delivery triads; formulation patents on multi-enzyme stability matrix (planned, **§16**) |
| **Clinical evidence base** | Multi-year clinical-channel sales; multiple peer-reviewed studies on photolyase + UV-endonuclease + OGG1 cocktails ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC6718248/)); over one million SILC SHEER 2.0 units sold ([BioSpace](https://www.biospace.com/photomedex-inc-release-over-one-million-neova-dna-damage-control-silc-sheer-sold)) | Planned UVB-challenge human study in Year 3 (n≈20); HRIPT and SPF substantiation in Years 2–3; published mechanistic literature for each component |
| **Channel** | Dermatologist / MD-dispense, brand DTC | Dermatologist / MD-dispense, brand DTC, plus differentiated occupational SKUs (military, aviation, space) |
| **Mission / ownership** | Conventional for-profit consumer-skincare brand | **Delaware PBC at incorporation**, glide path to steward ownership over Years 5–10 |
| **Price point** | $45–140 per SKU | $60–500 per SKU across Daily / Pro / Repair / Eye / Lip / Space tiers |

**What this implies strategically.** Neova proves that the category exists, that a clinical-channel DNA-repair sunscreen can sell through dermatologists, and that consumers will pay $45–140 per SKU for enzyme-based photoprotection. It is therefore the strongest single piece of de-risking for the Shield commercial thesis. Shield's differentiation against Neova is not category creation — it is depth of differentiation **inside** an already-validated category along four axes: (i) a **broader enzyme cassette** that pairs upstream ROS neutralization with downstream DNA repair rather than only the latter; (ii) an **active intracellular delivery system** via CPP fusions rather than passive liposomal surface deposition; (iii) a **fully vertically integrated recombinant manufacturing chassis** with documented unit economics rather than reliance on sourced extracts; and (iv) a **mission-locked PBC + steward-ownership structure** that creates a recruiting and brand differentiator no incumbent currently offers.

Neova should therefore be tracked as the primary commercial reference point in every market-research, channel-development, and pricing decision Helios makes through Year 4. Neova's product launches, claim language, and dermatologist KOL list are all directly relevant prior art for Shield's go-to-market plan.

### 6.3 Positioning statement

> "Shield Serum is the first intracellular, enzymatic photoprotection layer engineered for the people whose lives expose them to the most UV — pilots, soldiers, astronauts, climbers, and everyone living above the 35th parallel. We don't replace your SPF; we repair what gets through."

- **Premium / clinical-channel anchor**: dermatologist-recommended; first SKU at $60–90.
- **Distribution**: direct-to-consumer + dermatologist-clinic channel + selective specialty retail (e.g., Bluemercury, Sephora "clinical" pad).

### 6.4 Key collaborators

- **Melanoma Research Alliance**, **AIM at Melanoma**, **Skin Cancer Foundation** — credibility, education partnerships, possible co-branded high-altitude / outdoor-worker campaigns.
- **Cosmetic / derm brand partners** for co-development or ingredient licensing: Galderma, Pierre Fabre (Avène), L'Oréal Active Cosmetics (CeraVe, La Roche-Posay), Beiersdorf, Shiseido R&D, EltaMD.
- **Outdoor lifestyle brands** for niche co-marketing: Patagonia, Outdoor Research, REI co-op (especially in light of Patagonia's own steward-ownership values).

### 6.5 Financial considerations — Section 6

| Market metric | Estimate |
|---|---|
| **TAM** (global sun care 2030) | ~$16 B |
| **SAM** (premium / clinical sun-care + cosmeceutical, ~15% of sun-care + 10% of clinical-skincare) | ~$3–4 B |
| **SOM (Year 5)** | 0.1–0.5% of SAM = **$3–20 M revenue** (conservative) |
| **SOM (Year 8)** | 0.5–2% of SAM = **$15–80 M revenue** |
| **Pricing scenarios** | $60–90 (Daily) / $150–250 (Pro) / $300–500 (Repair); blended ASP ~$100 / SKU |
| **Anticipated gross margin** | 65–80% at CDMO scale (consistent with high-end cosmeceuticals) |
| **Marketing & sales cost** | **DTC**: $40–80 CAC / customer (mid-funnel digital, dermatologist referral) ; **clinical**: 20–30% of revenue allocated to clinic sampling, KOL events, journal advertising; **military/space**: minimal marketing, RFP-driven sales |

---

## 7. Target Customers and Early Markets

The pre-seed/seed go-to-market deliberately starts in **occupational and high-risk-geography niches**, then expands to broader prestige/clinical channels. This is the opposite of conventional cosmetics (which start in beauty retail) and aligns the company with grant funders (DoD, NASA, NIH NCI/NIAMS) and the highest unit-economics customers.

### 7.1 Occupational high-risk groups

#### Military personnel
- A systematic review of skin cancer in the US military confirmed elevated melanoma incidence vs. age-matched civilians ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC7262574/)).
- In one military cohort, melanoma represented ~5% of diagnosed malignancies vs. ~1% in the general population — a ~5× over-representation ([US Medicine](https://www.usmedicine.com/clinical-topics/cancer/which-military-personnel-are-most-at-risk-of-skin-cancer-study-has-answers/)).
- ~1 in 3 service members will develop skin cancer in their lifetime ([Cure Melanoma](https://www.curemelanoma.org/blog/melanoma-risk-in-the-military-community)).
- **Pain points**: prolonged outdoor exposure, austere environments, limited reapplication windows, glare/heat compromise of conventional sunscreens.
- **Pathway**: DoD/MTEC SBIR; Defense Health Agency Skin Cancer Prevention initiatives; VA dermatology partnerships; eventual DLA Troop Support catalog inclusion.

#### Airline pilots and cabin crew
- **Sanlorenzo et al. 2015 meta-analysis** (*JAMA Dermatology*, 19 studies, 266,431 participants): overall SIR for flight-based occupation = **2.21 (95% CI 1.76–2.77)**; pilots SIR **2.22**, cabin crew SIR **2.09**; pilot mortality SMR **1.83** ([JAMA Oncology](https://jamanetwork.com/journals/jamaoncology/fullarticle/2293944)).
- Companion *JAMA Dermatology* paper documented **UVA transmission through cockpit windshields**, providing the mechanism ([JAMA Dermatology](https://jamanetwork.com/journals/jamadermatology/fullarticle/2019958)).
- **Pain points**: chronic UVA exposure, glare-driven non-use of tinted sunscreens, cockpit dryness reducing reapplication.
- **Pathway**: airline occupational health partnerships (Delta, United, Lufthansa); ALPA / AFA-CWA union channels; FAA aviation medical examiners.

#### Astronauts and space workers
- Skin cancer risk is a recognized concern in long-duration spaceflight; NASA career limits cap exposure to <3% excess cancer mortality risk ([NASA SRAG](https://srag.jsc.nasa.gov/spaceradiation/why/why.cfm)).
- Mars-mission models suggest a **>3% radiation-induced cancer mortality risk**, exceeding acceptable limits ([CSU/NASA model](https://cvmbs.source.colostate.edu/researchers-uncover-new-clues-to-predict-the-risks-astronauts-will-face-from-space-radiation-on-long-duration-missions/)).
- **Pain points**: extreme UV exposure during EVA; restricted formulary; need for products tolerant to long shelf storage in low-pressure environments.
- **Pathway**: NASA SBIR (Spaceflight Health and Performance), ESA BIC (€50–150 K + business support), commercial spaceflight partners (SpaceX, Sierra Space).

### 7.2 Geographic high-risk regions

| Region | Melanoma rate (per 100,000) | Notes |
|---|---|---|
| **Utah, US** | **43.4** ([Axios SLC](https://www.axios.com/local/salt-lake-city/2024/07/01/utah-melanoma-rate-skin-cancer-sun-screen)) | #1 in US; founder's geography |
| Minnesota | 37.3 | Light-skinned population, high latitudinal UV |
| Vermont, Iowa | ~31 | High proportion of fair-skinned residents |
| Arizona | 31 | High UV index, outdoor lifestyle |
| Australia | ~50+ | Among highest globally |
| New Zealand | ~50+ | Among highest globally |

**Pathway**: Utah is the natural geographic anchor. Early outreach goes through (i) private dermatology practices and dermatopathology groups across the Wasatch Front, (ii) Intermountain Healthcare's network for community-clinic distribution conversations, (iii) the Utah Cancer Control Program for public-health partnership, and (iv) outdoor-recreation channels such as Ski Utah and REI Salt Lake City. The state's anomalously high melanoma incidence creates a defensible launch story without requiring any university affiliation.

### 7.3 Early-adopter psychographics

- **Prior melanoma / strong family history**: ~2.5 M melanoma survivors in the US (NCI SEER prevalence proxy).
- **High-income, high-education, biotech-curious**: longevity / "Don't Die" / Bryan Johnson community; healthspan-focused consumers; concierge dermatology patients.
- **MC1R-variant carriers** (red-haired, fair-skinned, freckled): a clinically definable subgroup with elevated melanoma risk and high motivation; could anchor a personalized SKU (Section 11).

### 7.4 Key collaborators

- **Military medical research**: USAMRDC / Combat Casualty Care Research Program; Defense Health Agency; Naval Health Research Center. Engagements are pursued as direct DoD-program partnerships (SBIR, BAA, OTA) rather than through any academic affiliate.
- **Aviation**: ALPA Aeromedical Office; airline occupational health; FAA Civil Aerospace Medical Institute (CAMI).
- **NASA / ESA**: Human Research Program; ESA medical operations; commercial: Sierra Space, Axiom Space.
- **High-risk-region dermatology networks**: private and integrated-system dermatology groups across the Intermountain West, Southwest, and Mountain Time Zone (e.g., Intermountain Health-affiliated derm practices, Banner Health derm, Mayo Clinic Arizona-affiliated private practices); Australian and New Zealand dermatology networks (Skin & Cancer Foundation Australia, Australasian College of Dermatologists).

### 7.5 Financial considerations — Section 7

| Segment | Initial cohort size (Y1) | Acquisition cost | Margin profile |
|---|---|---|---|
| Military (pilot SBIR + champion units) | 100–500 service members in pilot study | ~$0 marginal (grant-funded study); future RFP-based | Initially break-even; long-term high volume, lower price/unit ($30–60) |
| Aviation (one airline / 1 union pilot study) | 200–1,000 pilots & cabin crew | $80–150 CAC via union channels | High margin ($120–200 SKU, dermatologist-endorsed) |
| Space (NASA SBIR + 1 commercial partner) | 10–50 astronauts | $0 marginal (grant + partnership) | Halo/marketing value > direct revenue |
| Utah dermatology / high-risk regions | 5–10 derm offices, ~2,000 patient touchpoints/year | $40–80 CAC; sampling + KOL endorsement | Premium $60–250 SKU; physician dispensing channel |
| Early adopters (DTC) | 1,000–5,000 in first 12 months post-launch | $50–100 CAC | $60–250 ASP; subscription option |

---

## 8. Funding Strategy and Target Funders

The funding plan deliberately **front-loads non-dilutive capital** (grants) for 24–36 months before any meaningful equity dilution. This is feasible because (a) the work mapping to grant calls is the same work the company needs to do regardless, and (b) the equity story improves rapidly with each grant + clinical data milestone.

### 8.1 US non-dilutive funding — SBIR / STTR

| Program | Phase I budget cap | Phase II budget cap | Submission cycle |
|---|---|---|---|
| **NIH SBIR / STTR** (NIAMS, NCI, NIBIB) | **$323,090** (waiver possible) | **$2,153,927** | Standard receipt dates Sep / Jan / Apr |
| **NIH Commercialization Readiness Pilot (CRP)** | – | up to **$4,191,495** | Annual |
| **DoD SBIR/STTR** (CDMRP Skin Cancer; MTEC; AFRL Operational Medicine) | ~$250–300 K | ~$1.5–2 M | Topic-call driven |
| **NASA SBIR/STTR** (Human Research Program; Spaceflight Health) | ~$150 K Phase I | ~$850 K Phase II | Annual call |
| **NSF SBIR/STTR** (Biological & Chemical Technologies) | $305 K | $1.25 M | Twice yearly |

**Mapping to mission:**

| Agency | Best topic fit | Story |
|---|---|---|
| NIH NCI | Cancer prevention; chemoprevention | Photolyase + SOD + CPP delivery for high-risk MC1R+ cohort |
| NIH NIAMS | Skin biology, photoaging | Intracellular antioxidant cascade for photoaging mitigation |
| DoD MTEC / DHA | Warfighter readiness; force health protection | Operationally tolerant sunscreen for prolonged outdoor missions |
| NASA HRP | Spaceflight skin damage; EVA protection | Stable enzymatic photoprotection for long-duration missions |

**Success rate reality check**: NIH SBIR Phase I success fell to **9.9% in 2024** ([LinkedIn / Macolini](https://www.linkedin.com/posts/kirk-macolini-25148b12_nih-sbir-sttr-activity-7328164071042686976-fsG7)). Plan for **3–5 simultaneous submissions per cycle** to maintain ~30–40% portfolio hit rate.

### 8.2 EU and international non-dilutive

| Program | Award size | Notes |
|---|---|---|
| **EIC Accelerator** | **€2.5 M grant + €0.5–10 M equity** ([EIC](https://eic.ec.europa.eu/eic-funding-opportunities/eic-accelerator_en)) | Blended finance most common (79% of 2024 awardees); 2025 cut-offs Mar 12 / Oct 1 |
| **EIC Pathfinder** | €3–4 M / 3–4 years | Early-stage; suits enzyme engineering foundational work |
| **Eurostars-3 (EUREKA)** | €0.5–5 M / project | Collaborative SME R&D; fast-track into EIC Accelerator |
| **Horizon Europe Cluster 1 (Health)** | €5–15 M (consortium-based) | Large consortia; harder to lead as SME |
| **ESA BIC** | €50–150 K + business support | Spaceflight-relevant angle |
| **Innovate UK Smart Grants** | up to £500 K | If UK subsidiary or partner |
| **Bpifrance i-Lab / PASS Deeptech** | €90–300 K | French collaborator partnership |

### 8.3 Foundations and disease-focused funding

- **Melanoma Research Alliance (MRA)** — Established Investigator and Young Investigator Awards; corporate sponsorship channels.
- **Skin Cancer Foundation** — research grants and ambassador programs.
- **AIM at Melanoma** — research and patient-engagement partnerships.
- **NASA Translational Research Institute for Space Health (TRISH)** — boundary-pushing astronaut health awards.

### 8.4 Dilutive capital

| Source | Stage | Typical check | Notes |
|---|---|---|---|
| **Angels / friends & family** | Pre-seed | $25–100 K | Often via SAFE; 20–30% discount, $5–10 M cap |
| **Pre-seed funds** (Indie.vc, Hummingbird, AlleyCorp, mission-aligned biotech specialists) | Pre-seed | $250 K–$1 M | After first SBIR award |
| **Seed VCs** (Khosla, Lux, Andreessen Bio + Health, 8VC, Pillar) | Seed | $2–5 M | After human UVB-challenge data |
| **Series A** (a16z Bio + Health, ARCH, Foresite, ICONIQ Bio) | Series A | $10–25 M | After MoCRA-compliant launch + clinical data |
| **Crowdfunding** (Wefunder, StartEngine) | Post-launch | $500 K–$5 M | After safety data; high mission resonance |
| **Strategic investors** (L'Oréal BOLD, Unilever Ventures, Beiersdorf Venture Capital, Galderma) | Seed/A/B | $1–10 M | Distribution and channel optionality |

### 8.5 Data and milestones required for each tier

| Funder | Milestones required |
|---|---|
| NIH SBIR Phase I | Defensible scientific hypothesis, PI 50%+, letters of support |
| NIH SBIR Phase II | Phase I data showing milestone achievement |
| Seed VC | In vitro composite efficacy + pilot HRIPT + at least one SBIR or grant in hand |
| Series A | Pilot UVB-challenge human data + MoCRA launch SKU revenue or LOIs + cGMP CDMO supply agreement |
| Strategic (cosmetic) | Pilot launch + repeatable formulation + brand-fit |
| Strategic (clinical) | Phase I clinical data + IND for at least one therapeutic indication |

### 8.6 Financial considerations — Section 8

**Pre-seed → Seed glide path (lean case):**

| Source | Year 1 | Year 2 | Year 3 |
|---|---|---|---|
| Friends & family SAFE | $500 K | – | – |
| SBIR Phase I (1–2 awards) | $300 K (1 award) | $300 K | – |
| SBIR Phase II | – | – | $2.1 M |
| EIC Pathfinder (EU subsidiary) | – | $1 M | $1 M |
| Foundation grants (MRA, Skin Cancer Foundation) | $50 K | $150 K | $200 K |
| Seed VC | – | $2.5 M | – |
| **Total annual inflow** | **$850 K** | **$3.95 M** | **$3.3 M** |
| **Cumulative dilution** (excluding option pool) | ~0% | ~22% (seed @ $11 M post) | ~22% |

**Cash runway per funding event:** lean burn of ~$1.5 M/year (Y1), $2.5 M/year (Y2), $4 M/year (Y3) implies an 8–18 month runway between events — manageable but requires disciplined grant-writing cadence.

**Trade-off principle**: every dollar of non-dilutive capital prevents ~$3–5 of dilution at seed valuations. Hence the rule: **never close a priced round before exhausting the next plausible SBIR cycle, unless there is a competitive deal or strategic reason to do so.**

---

## 9. Analytical Frameworks: SWOT v2, Porter's Five Forces, Risk Register

This section translates the bioprocess, market, and customer arguments developed in **§§1–7** into three standard strategic-analysis frameworks: a refreshed SWOT, Porter's five forces, and an explicit risk register with mitigations and earmarked contingency budget. Each framework is read against a single planning question. The SWOT asks "where does the platform structurally win or lose?" — it is the right frame for board-level discussion of capital allocation and partnership choice. Porter's five forces ask "who captures the value the platform creates?" — it is the right frame for pricing, channel strategy, and supplier negotiation. The risk register asks "what could blow this up, how likely is each path to ruin, and what does it cost to insure against?" — it is the right frame for setting the contingency line in the three-year budget (§10) and for setting the diligence agenda investors should expect.

Three cross-framework conclusions stand out from the analyses that follow. First, the platform's biggest **strength is also its biggest weakness**: the multi-enzyme cascade differentiates the product against every named competitor, but it multiplies stability, formulation, and regulatory complexity in ways that a single-enzyme incumbent does not face. Second, **supplier power is the most addressable force**: dual-sourcing IMAC resins, validating an in-house *E. coli* expression pipeline in parallel with Nuclera, and engineering toward tag-less purification are explicit programmatic responses that reduce supplier leverage over Years 2–3. Third, the highest-impact risks cluster around **formulation stability (Risk 1), regulatory reclassification (Risk 4), and freedom-to-operate on photolyase (Risk 6)**; these three risks should collectively account for the bulk of the 15% contingency reserve and for the diligence work investors will ask the company to do before a seed close.

### 9.1 SWOT v2 (expanded for multi-enzyme platform)

| | **Strengths** | **Weaknesses** |
|---|---|---|
| **Internal** | • Defensible bioprocess chassis already designed (Ingram, 2025); $1,250/kg lab-scale cost target<br>• Multi-enzyme cascade differentiates beyond any single-enzyme sunscreen competitor<br>• AI + Nuclera DBTL loop creates iteration speed advantage<br>• Founder anchored in highest-incidence US state with clear customer empathy<br>• Mission-aligned ownership structure (PBC + steward path) is recruiting and retention edge | • Multi-enzyme stability in topical formulation is unproven at scale<br>• Founder team currently single PhD-stage; needs commercial co-founder<br>• Capital-intensive vs. small-molecule actives<br>• CPP immunogenicity not de-risked for chronic daily use<br>• Brand-building expertise not yet on team |
| **External** | **Opportunities**<br>• $16 B sun-care market growing 4.2–6.1% CAGR<br>• Rising melanoma incidence (+46.6% decade)<br>• Regulatory tailwind for biotech-derived actives under MoCRA<br>• Underserved occupational segments (pilots, military, astronauts)<br>• Strategic partner appetite (L'Oréal, Galderma, Beiersdorf) | **Threats**<br>• MC1R agonists (SIK inhibitors; afamelanotide expansions) as substitute<br>• Low-cost SOD suppliers undercutting cosmetic-grade pricing<br>• FDA enforcement uncertainty under post-MoCRA implementation<br>• Macroeconomic compression of premium consumer spend<br>• Patent-suite (AGI Dermatics/Roche legacy) FTO risk for photolyase+delivery combinations |

### 9.2 Porter's Five Forces

| Force | Intensity | Analysis & mitigation |
|---|---|---|
| **Supplier power** | **Medium–High** | Specialized resins (Cytiva Ni Sepharose Excel) sole-sourced; Nuclera is a single-vendor platform. **Mitigation**: dual-source resin (Bio-Rad, Tosoh); de-risk Nuclera dependency by validating in-house *E. coli* expression in parallel; long-term: design enzymes for tag-less purification. |
| **Buyer power** | **Medium** | Cosmetic retail buyers (Sephora, Ulta) extract substantial margin; **dermatologist channel** and **DTC subscription** give pricing power; military/space procurement is RFP-driven but margins remain reasonable at niche scale. |
| **Threat of substitutes** | **High** | Mineral sunscreens, antioxidant cosmetics, MC1R agonists, future small-molecule mimetics. **Mitigation**: clear mechanistic differentiation (intracellular + multi-enzyme); clinical evidence package; combinations rather than competition. |
| **Threat of new entrants** | **Medium** | Bioprocess scale-up and CPP delivery have learning curves; MoCRA safety substantiation is a real moat. **Mitigation**: build trade-secret know-how on formulation; file process and combination patents; lock down preferred-CDMO relationship. |
| **Competitive rivalry** | **Medium–High** | The DNA-repair-sunscreen category is small but no longer empty: ISDIN, Heliocare, and NEOVA all have established clinical-channel positions, with NEOVA having sold seven-figure SKU volumes (§6.2.1). Broader antioxidant cosmetic market is crowded but no incumbent currently combines upstream ROS neutralization, downstream DNA repair, and active CPP delivery in one product. **Mitigation**: own the "intracellular photoprotection" category through publishing, education, and clinical partnership; track Neova product launches and claim language quarterly as competitive intelligence. |

### 9.3 Risk register

| # | Risk | Category | Probability | Impact | Mitigation | Contingency budget |
|---|---|---|---|---|---|---|
| 1 | Multi-enzyme cream stability < 12 months | Technical | Med | High | Encapsulation (liposomes, lipid nanoparticles); lyophilized dual-chamber format | $80–200 K formulation R&D |
| 2 | CPP-fusion immunogenicity (anti-TAT antibodies) | Technical/clinical | Low–Med | High | Alternative CPPs (R9, Penetratin); rotation strategy; IEDB screening | $100–300 K |
| 3 | IMAC resin cost > model | Manufacturing | Med | Med | Continuous chromatography; tag-removal engineering | $50–150 K |
| 4 | FDA reclassifies enzyme cosmetics as drugs | Regulatory | Low–Med | Very High | Maintain rigorously cosmetic claim language; bifurcate into separate drug-development program for prevention claims | $250–500 K legal/regulatory + program restart |
| 5 | MoCRA GMP rule increases COGS | Regulatory | Med | Med | Build to ICH Q7/Q11-like standards from outset; CDMO already cGMP-compliant | $30–100 K compliance |
| 6 | Photolyase patent (AGI/Roche) FTO blocker | IP | Med | High | FTO opinion early; design around (e.g., non-CPD-only photolyases; new CPP designs); licensing if needed | $40–120 K (FTO + licensing) |
| 7 | NIH SBIR success rate <10% disrupts non-dilutive plan | Financial | High (already true) | Med | Diversify across DoD, NASA, NSF, EIC; over-apply 3–5× per cycle | – |
| 8 | Seed VC market for biotech contracts | Financial | Med | High | Stretch bridge SAFE; pull forward strategic partner conversations | $1–2 M bridge capacity |
| 9 | Competitor (MC1R agonist) achieves OTC approval | Market | Low–Med | Med | Position as complement; partner with such competitor; preserve combination optionality | – |
| 10 | Co-founder / key scientist attrition | Operational | Med | High | Generous vesting, mission lock-in via PBC charter; strong advisor bench | – |
| 11 | High-altitude / outdoor channel cannibalization by mass brands | Market | Low | Med | Direct-to-dermatologist channel; clinical evidence moat | – |
| 12 | E. coli endotoxin contamination in topical product | Quality | Low–Med | High | Endotoxin removal (Triton X-114, polymyxin B affinity) validated in DSP | $20–60 K LAL assay & validation |

### 9.4 Financial considerations — Section 9

**Contingency reserve**: budget a **15% contingency on total operating spend** over Years 1–3 (~$450 K cumulative on a $3 M lean plan; ~$1.1 M on a $7.5 M medium plan). Highest-impact risks (Risks 1, 4, 6, 8) collectively justify earmarking $500–800 K of that reserve specifically for formulation, regulatory, IP, and bridge contingencies.

---

## 10. Business Model Canvas and Timeline

### 10.1 Business Model Canvas

| Block | Content |
|---|---|
| **Key Partners** | CDMOs (Lonza, Fujifilm Diosynth, KBI); Nuclera; gene-synthesis vendors (Twist, IDT); resin suppliers (Cytiva, Bio-Rad); private biotech incubators (BioLabs, LabCentral, Altitude Lab, JLABS); independent dermatology KOLs and clinical CROs; foundation partners (MRA, AIM); regulatory consultants; military / NASA / airline partners; cosmetic strategics (Galderma, L'Oréal Active, Beiersdorf) |
| **Key Activities** | Protein engineering (Nuclera + AI DBTL); fermentation & purification process development; formulation & stability; clinical / human-volunteer studies; grant writing; regulatory affairs; brand & community building |
| **Key Resources** | T-SOD platform & know-how; AI/Nuclera DBTL infrastructure; founder & advisor network; PBC charter + mission; clinical evidence portfolio; IP estate (process, formulation, combination patents) |
| **Value Propositions** | • **Consumers**: "Intracellular photoprotection — the layer your SPF can't replace."<br>• **Dermatologists**: clinical evidence, dispense-grade quality, education<br>• **Military / aviation / space**: operationally tolerant, broad-spectrum biological repair<br>• **Strategic partners**: defensible biotech-derived active for portfolio expansion |
| **Customer Relationships** | DTC subscription + community (Discord/newsletter for high-altitude/outdoor cohorts); dermatologist dispense; co-branded military/aviation partnerships; B2B ingredient supply to strategics (long-term option) |
| **Channels** | Direct-to-consumer e-commerce; dermatologist clinics; specialty retail (selective); military supply chains; airline occupational-health programs; NASA/ESA |
| **Customer Segments** | Occupational (military, pilots, astronauts); geographic high-risk (Utah, AU/NZ, MN, AZ); psychographic (longevity, family history, MC1R variants); clinical (post-melanoma surveillance, post-procedure) |
| **Cost Structure** | R&D and protein design (largest in pre-seed); CDMO fermentation & DSP; regulatory & safety substantiation; clinical studies; marketing & sales (rises later); legal / IP; people |
| **Revenue Streams** | Direct product sales (multiple SKUs); ingredient supply / licensing to cosmetic strategics; clinical / pharmaceutical milestones (if BLA pathway pursued); SBIR/grant funding (non-dilutive R&D revenue) |

### 10.2 Timeline (0–7 years, narrative Gantt)

```
Year 0  ┃ Form PBC; SBIR I drafted; F&F SAFE; advisors signed
Year 1  ┃ Construct design + Nuclera DBTL R1-R3; first SBIR I award; pilot fermentation 1 L
Year 2  ┃ Top variants → pilot 10–100 L (CDMO); HRIPT pilot; SBIR II application + EIC Pathfinder
Year 3  ┃ UVB-challenge human study (n=20); MoCRA Shield Daily launch (Utah-first); seed round closes
Year 4  ┃ Shield Pro launch (military, aviation); SBIR Phase IIB / DoD; cGMP supply lock-in; Series A
Year 5  ┃ Shield Repair + Shield Eye launches; EU launch via subsidiary; first strategic ingredient deal
Year 6  ┃ IND filed for "prevention of actinic keratosis" (drug arm); steward-ownership glide-path begins
Year 7  ┃ Phase I clinical readout (drug arm); ESOP refresh; revenue $30–80 M; profitability decision point
```

### 10.3 Three-year operating budget

| Category | Lean ($K) | Medium ($K) | Aggressive ($K) |
|---|---|---|---|
| **Year 1 (pre-seed)** | | | |
| People (2 FT + 0.5 FT) | 320 | 450 | 600 |
| R&D (Nuclera, gene synth, assays) | 280 | 420 | 700 |
| Lab & overhead | 100 | 180 | 250 |
| Legal / regulatory / IP | 60 | 100 | 180 |
| Contingency (15%) | 110 | 165 | 260 |
| **Year 1 total** | **870** | **1,315** | **1,990** |
| **Year 2 (seed)** | | | |
| People (4–6 FT) | 600 | 900 | 1,400 |
| CDMO fermentation pilot | 200 | 500 | 1,000 |
| Formulation + stability | 150 | 280 | 500 |
| HRIPT + safety substantiation | 80 | 150 | 250 |
| Regulatory / IP / FTO | 80 | 150 | 250 |
| Brand / marketing prep | 30 | 100 | 300 |
| Contingency (15%) | 170 | 310 | 555 |
| **Year 2 total** | **1,310** | **2,390** | **4,255** |
| **Year 3 (post-seed / launch)** | | | |
| People (8–12 FT) | 1,000 | 1,600 | 2,800 |
| CDMO cGMP pilot batch | 200 | 500 | 1,200 |
| Human UVB-challenge study | 150 | 300 | 600 |
| MoCRA dossier + launch ops | 100 | 250 | 500 |
| Marketing & sales (Utah-first launch) | 100 | 400 | 1,500 |
| Regulatory / IP / FTO | 100 | 200 | 400 |
| Contingency (15%) | 245 | 488 | 1,050 |
| **Year 3 total** | **1,895** | **3,738** | **8,050** |
| **3-year total** | **$4.1 M** | **$7.4 M** | **$14.3 M** |
| **Source-of-funds match** | Grants $1.5 M + F&F $0.5 M + Seed $2 M = $4 M | Grants $2.5 M + F&F + Seed $4.5 M + Strategic $0.5 M = $7.5 M | Grants $3 M + Seed $6 M + Series A $7 M = $16 M |

### 10.4 Sources-and-uses summary (medium case)

| Source | Amount | Use |
|---|---|---|
| Friends & family SAFE | $0.5 M | Year 1 operations |
| SBIR Phase I + NIH/DoD/NASA | $0.9 M | Protein engineering + Nuclera |
| SBIR Phase II / EIC Pathfinder | $2.2 M | Pilot fermentation + safety |
| Foundations | $0.4 M | Education & high-risk cohort outreach |
| Seed round | $3.0 M | Year 2–3 scale-up + launch |
| Strategic / bridge | $0.5 M | Bridge to Series A |
| **Total inflows (Y1–Y3)** | **$7.5 M** | Matches $7.4 M medium budget with ~$0.1 M buffer |

### 10.5 Key collaborators

- **Incubators / accelerators**: IndieBio (SOSV), Petri (Pillar VC), Y Combinator (bio track), MassBio, BioLabs, JLABS, Altitude Lab (Salt Lake City), Utah Tech Council.
- **Contract labs**: Curia, Aragen, Nuclera (technology partner), Twist, IDT.

### 10.6 Financial considerations — Section 10

The medium-case budget aligns to a **post-seed valuation of ~$15–20 M** (typical for biotech seed with grant + clinical pilot data) and a **Series A valuation of $35–60 M** by Month 36 — assuming UVB-challenge data meets pre-specified endpoints. Lean case is bootstrap-grade and depends on hitting 2 of 3 SBIR awards; aggressive case requires earlier VC commitment.

---

## 11. Pitfalls and Pivots (Including MC1R Agonists)

No plan of this complexity survives first contact with the market unchanged. This section identifies the most likely places where the Shield Serum strategy will need to bend, names the competitor class with the highest probability of forcing a strategic pivot (MC1R agonists), and enumerates the pivot directions that remain attractive given the underlying platform assets. The point of the exercise is not to predict which pivot will happen, but to make sure that each one is **operationally pre-rehearsed**: each pivot path lists its trigger condition, the contractual or technical work that would have to be in place before it could be executed, and an order-of-magnitude budget. Readers should treat the pivot table in **§11.3** the way they would treat a fire-drill map — not a prediction, but a tool that exists so the company does not have to invent its response under stress.

### 11.1 The MC1R-agonist competitive landscape

**Mechanism background.** The melanocortin-1 receptor (MC1R) regulates melanogenesis on melanocytes. Loss-of-function MC1R variants (red hair, pale skin) correlate strongly with melanoma risk. Pharmacologically activating MC1R or its downstream effectors induces eumelanin synthesis — a UV-independent "tan" that provides photoprotection.

**State of the art:**

- **Afamelanotide (Scenesse, Clinuvel)** — synthetic α-MSH analog; binds MC1R and stimulates eumelanin production. FDA-approved October 2019 for **erythropoietic protoporphyria (EPP)** ([Clinuvel Scenesse](https://www.clinuvel.com/pharmaceuticals/products/scenessenon-professional/); [FDA label](https://www.accessdata.fda.gov/drugsatfda_docs/label/2024/210797s007lbl.pdf)). Subcutaneous 16-mg implant every 2 months. Pipeline indications include variegate porphyria, vitiligo, xeroderma pigmentosum.
- **MGH / David Fisher lab — SIK inhibitors** (Mujahid et al., *Cell Reports*, 2017; [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5549921/)): topical salt-inducible kinase inhibitors activate the MITF/CREB pathway downstream of MC1R, inducing skin darkening *without* requiring functional MC1R — relevant for red-haired / MC1R-deficient individuals. Pre-clinical; not yet OTC or prescription.
- **MGH 2021 NNT pathway** ([MGH press release](https://www.massgeneral.org/news/press-release/Biochemical-pathway-to-skin-darkening-holds-implications-for-prevention-of-skin-cancers)): NNT inhibitors confer separate UV-DNA-damage protection — another mechanism in the same space.

### 11.2 Pitfalls of the Shield Serum strategy

1. **Regulatory complexity of multi-protein biologics.** A four-enzyme cosmeceutical is more difficult to characterize, stabilize, and validate than a single small molecule. MoCRA safety substantiation becomes proportionally more involved.
2. **Manufacturing cost vs. simpler small molecules or peptides.** Even at the $1,250/kg base, COGS per unit of bioactivity remains higher than for chemical UV filters or small-molecule antioxidants.
3. **Immunogenicity or off-target effects.** Repeat topical exposure to human proteins is low-risk for self-tolerance, but the TAT peptide is HIV-derived and the photolyase is non-human; immunogenicity must be characterized.
4. **Competitive pressure from MC1R-based or other alternative strategies.** A topical SIK inhibitor approved as OTC photoprotection could expand the "active prevention" category in ways that either help (validates the category) or hurt (consumers choose one or the other).
5. **Consumer education burden.** "Intracellular enzymatic" is harder to explain than "SPF 50." Mitigated by clinical evidence and dermatologist endorsement; consumes marketing dollars.

### 11.3 Pivots and integrations

| Pivot | Trigger | Approach |
|---|---|---|
| **MC1R combination product** | Successful Phase II for SIK inhibitor competitor | Approach Harvard / MGH OTD as an arms-length licensee; in-license SIK chemistry; reformulate as combination (Shield + MC1R activation) |
| **Niche occupational SKU only** | Mass-market traction fails Year 3 | Concentrate on military / aviation / space / clinical-dermatology channels; ride higher unit margins on smaller volume |
| **Post-procedure / post-melanoma surveillance** | Strong pilot data in cancer-survivor cohort | Pursue medical-device or biologic regulatory pathway for "skin-cancer recurrence reduction" indication |
| **Personalized regimens for MC1R variants** | 23andMe / Color Genomics partnership opportunity | Genotype-tailored SKU (e.g., heavier photolyase in MC1R-deficient individuals) |
| **Pure ingredient supplier** | Brand-building proves slow / expensive | Pivot to B2B ingredient sales to L'Oréal, Galderma, Beiersdorf; lower margin but lower marketing burden |
| **Therapeutic spin-out** | Strong IND-enabling preclinical data | Spin out drug program; keep cosmetic program as cash-flow business |

### 11.4 Key collaborators

- **MGH Fisher Lab IP** — followed as both competitive intelligence and as a candidate in-license target for combination products (SIK-inhibitor chemistry layered onto Shield). Engagement is exclusively through Harvard / MGH Office of Technology Development as a transactional licensee, not as a research collaborator.
- **Clinuvel** — selectively, as a benchmark or future combination partner; non-overlapping indications today.
- **23andMe Research / Color Genomics** — for MC1R-genotype-tailored product development.

### 11.5 Financial considerations — Section 11

| Pivot scenario | Cost to execute | Revenue impact | Investor-narrative impact |
|---|---|---|---|
| MC1R combination | $500 K–$1.5 M (licensing fees + reformulation) | +30–80% ASP at clinical channel | Strong positive |
| Niche-only refocus | Save $1–3 M marketing spend | Cap revenue at $10–30 M but expand margin | Mixed (smaller TAM) |
| Post-procedure / oncology | $2–5 M additional regulatory | Higher per-patient value ($500–2,000) | Strongly positive |
| Personalized / MC1R-tailored | $300–800 K (genotype panel partnerships) | +25–50% per-customer LTV | Positive (data moat) |
| Pure ingredient supplier | Save $3–6 M in brand spend | 60–70% revenue, 20–30% margin → ~$15–30 M business | Mixed (less optionality) |
| Therapeutic spin-out | Requires Series A+ from drug-focused investors | New equity capital; cosmetic business preserved | Positive for both arms |

---

## 12. Innovative Business Structure and Ownership Design

The proposed structure intentionally separates mission control, economic ownership, and operational governance — to lock in long-term mission alignment while remaining VC-compatible at the early stage.

### 12.1 Baseline structure at incorporation

**Year 0 entity:** Delaware **Public Benefit Corporation (PBC)** with charter language identifying the specific public benefit as: *"to reduce the global incidence and burden of skin cancer through accessible, biologically active photoprotection, with prioritized service to occupationally and geographically high-risk populations."*

- Compatible with standard VC term sheets (Kickstarter, Amalgamated Bank, King Arthur Baking are notable VC-funded PBCs).
- Directors must balance stockholder pecuniary interest, the interests of those materially affected by the corporation's conduct, and the stated public benefit ([§362](https://delcode.delaware.gov/title8/c001/sc15/)).
- Biennial benefit report required.

### 12.2 Employee ownership and governance — pre-seed and seed

| Mechanism | Detail |
|---|---|
| **Option pool** | 15% pre-money at incorporation; refresh to 15% before Series A ([Carta benchmarks](https://carta.com/learn/startups/equity-management/option-pool/)) |
| **Founder restricted stock** | 4-year vest, 1-year cliff; double-trigger acceleration on change-of-control + termination without cause |
| **Employee representation** | One non-voting board observer seat reserved for an employee-elected representative once headcount ≥ 10 |
| **Reserved matters requiring broad consent** | Mission changes (charter amendments), sale of company, major (>25% headcount) layoffs, change in core enzyme platform — require **66% of all employees** plus standard board approvals |
| **Annual mission audit** | Independent third-party benefit assessment (B Lab certification or equivalent) — public-facing |

### 12.3 Path toward steward ownership (Years 5–10)

The model deliberately follows the **Patagonia / Holdfast Collective** template, scaled appropriately for a biotech ([Patagonia Ownership](https://www.patagonia.com/ownership/); [Verfassungsblog analysis](https://verfassungsblog.de/the-transfer-of-ownership-in-the-patagonia-case/)):

```
After profitability (Year 7–10 trigger):

  ┌──────────────────────────────────────────────────────┐
  │ Helios Bioactives PBC                                │
  │   Voting stock (~2%): Helios Stewardship Trust       │
  │     - controls board appointments + mission veto     │
  │     - non-transferable                               │
  │   Non-voting stock (~98%): Helios Health Foundation  │
  │     - 501(c)(4) social-welfare org                   │
  │     - receives all dividends                         │
  │     - funds skin-cancer prevention programs           │
  │       in high-risk occupational & geographic groups  │
  │ Existing VC / employee shareholders: bought out at   │
  │ fair value during the transition (Patagonia model)   │
  └──────────────────────────────────────────────────────┘
```

**Alternative (lighter) — Purpose Foundation "golden share" model** ([Columbia Law CLS Blue Sky](https://clsbluesky.law.columbia.edu/2021/05/10/private-ordering-in-social-enterprise-new-corporate-structures-for-mission-commitment/)):

- Helios Stewardship Trust holds 1 "golden share" with veto over sale, liquidation, dissolution, or charter mission changes.
- Voting stock (insiders) and economic stock (employees + investors) function normally otherwise.
- Less capital-intensive than the full Patagonia model; can be in place pre-Series A.

### 12.4 Founder roles — alternatives to a conventional CEO

| Option | Description | Fit |
|---|---|---|
| **Single CEO (default)** | One executive with full operational authority | Standard; investor-preferred; recommended pre-Series A |
| **Co-CEO / scientific director model** | CSO + Operating CEO with co-equal authority; mission anchored in CSO | Good for mission preservation; requires excellent partnership chemistry |
| **Rotating leadership committee** | 3-person rotating chair every 12–18 months | Unusual; better suited to Year 5+ stable operations |
| **Steward board model** | Permanent CSO + Operating CEO + Steward Director (mission); CEO reports to all three | Best for late-stage steward-owned phase |

**Recommendation:** start with single CEO + strong CSO; transition to steward-board model at Year 5+ when revenue is durable.

### 12.5 Key collaborators

- **Legal**: counsel with PBC + steward-ownership experience — e.g., **Holland & Knight, Cooley, Wilson Sonsini PBC practices; Purpose Foundation US team**.
- **Employee ownership advisors**: Project Equity, Common Trust, Ownership Works.
- **B Lab** for certification.

### 12.6 Financial considerations — Section 12

| Item | Cost |
|---|---|
| Incorporation + PBC charter (legal) | $8–20 K one-time |
| Steward-ownership transition advisory (Year 5–10) | $200–600 K (transaction; requires fair-value buyout of existing shareholders) |
| Annual benefit report (B Lab or equivalent) | $5–25 K/year |
| Purpose-trust legal setup | $30–80 K one-time |
| Employee ownership trust (501(c)(4)) setup | $40–120 K |

**Impact on fundraising:** PBC adds ~1 hour of investor diligence on average; no material premium or discount. Steward-ownership transition is post-revenue and does not constrain seed/Series A fundraising. The mission/benefit story is, in practice, a **net positive** with mission-aligned funds (Kapor Capital, Lever VC, Better Ventures, RethinkImpact, Spring Mountain).

**Long-term capital recycling:** once profitable, the foundation/trust model directs surplus dividends into prevention programs (subsidized SKUs for veterans, free distribution to high-altitude rural communities, research grants to MRA/AIM). The Patagonia model channels ~$100 M/year this way ([Patagonia Ownership](https://www.patagonia.com/ownership/)).

---

## 13. Hiring Strategy, Jurisdiction, and Early Roles

The hiring plan is the lever that converts capital into capability. This section therefore links three things that are usually written separately: the **jurisdictional decision** about where work actually happens (US and EU mirror, with selective UK and Australian hires), the **functional roles** that need to be filled in what order, and the **engagement structure** for each role (full-time employee, fractional consultant, advisor with equity, contract research organization). Because the company is built around a Delaware PBC headquarters operating out of private biotech incubator space rather than a university wet lab, every hire is treated as an at-will employee or contractor of the company itself, with no dual academic-industrial appointments. That structural simplicity has implications for compensation benchmarks (full-time market rates rather than university-discounted rates), for IP ownership (clean assignment from day one), and for SBIR eligibility (no nonprofit subaward complications). The plan that follows assumes those constraints throughout.

### 13.1 Jurisdiction and cross-Atlantic hiring

**SBIR constraint reminder:** ≥51% US ownership, principal performance in US, PI ≥50% time at applicant. EU collaborators are still possible but must fit within the SBIR subcontracting cap (≤33% Phase I; ≤50% Phase II).

**Three options for EU/non-US collaborators:**

| Option | Pros | Cons |
|---|---|---|
| **Remote employment via US PBC** (using US-based PEO/EOR like Deel, Remote.com) | Single legal entity; fast onboarding | Worker classification risk; EU labor law may be more protective than expected; some EU benefits costly |
| **EU subsidiary** (GmbH in Germany, BV in Netherlands, SAS in France) | Direct EU grant eligibility (EIC, Horizon); cleanest hiring | $5–20 K to incorporate; transfer pricing complexity |
| **Independent contractor / consulting** | Cheapest, fastest; useful for advisory & part-time roles | Cannot be primary employment for senior FTEs; misclassification risk over time |

**Recommendation**: US PBC + EU subsidiary at the point the first EU grant or first EU FTE is anticipated (typically Month 12–18). Until then, use EOR (Deel) or consulting agreements.

### 13.2 Early roles

| Role | Stage | Type | Comp range (US) | Equity |
|---|---|---|---|---|
| **CEO / Co-founder, Mission & Vision** | Day 0 | FTE | $90–160 K (pre-seed) → $200–280 K (seed) | Founder stake |
| **CSO / Co-founder, Scientific** | Day 0 | FTE | $120–200 K (PayScale CSO biotech median ~$242 K, range $133–358 K) ([PayScale](https://www.payscale.com/research/US/Job=Chief_Scientific_Officer_(CSO)/Salary/10ed8dfc/Biotechnology)) | Founder stake |
| **Lead Protein Engineer / Computational Biologist** | Month 0–6 | FTE | $130–180 K | 0.5–2% options |
| **Head of Bioprocess & Manufacturing** | Month 6–12 | FTE | $180–280 K | 0.4–1.5% |
| **Dermatology / Photobiology Clinical Lead** | Month 6–12 | 0.2 FTE consulting → FTE Yr 2 | $250–600/hr; $250 K loaded FTE | 0.3–1% (or advisor 0.1–0.5%) |
| **Regulatory & Clinical Strategy Lead** | Month 6–12 | Consultant → FTE Yr 2 | Director Regulatory Affairs avg ~$176 K ([ZipRecruiter](https://www.ziprecruiter.com/Salaries/Director-Regulatory-Affairs-Salary)); Senior Director $260–285 K | 0.3–1% |
| **Brand & Commercial Lead** | Year 2 | FTE | $130–200 K | 0.3–0.8% |
| **QA Lead** | Year 2 | FTE | $110–160 K | 0.2–0.5% |
| **EU R&D Lead** (via subsidiary) | Year 2 | FTE | €110–160 K (~25–35% below US equivalents) | Subsidiary equity / phantom |

### 13.3 Engagement structures

- **Friends and experts**: consulting agreements with clear IP assignment ; equity-only advisor agreements (0.1–0.5%, 2-year vest).
- **PIs at universities**: STTR subcontract arrangements; collaborative grants (NIH R-series); SBIR Phase I/II subaward (≤33% / ≤50%).
- **Part-time roles**: especially for regulatory, clinical, and brand functions in Year 1; transition to FTE based on funding gates.

### 13.4 Key collaborators

- **Immigration & employment counsel**: Erickson Immigration, Vialto Partners; UK/EU local employment counsel.
- **PEO/EOR**: Deel, Remote.com, Velocity Global.
- **Independent advisory affiliations**: paid scientific advisory board (SAB) seats and consulting agreements with senior dermatology, photobiology, and bioprocess experts — not joint academic appointments. The company explicitly avoids dual academic-industrial roles for full-time staff to keep IP ownership clean and to maintain regulatory traceability for cGMP work.

### 13.5 Financial considerations — Section 13

| Year | People spend (lean) | People spend (medium) | People spend (aggressive) |
|---|---|---|---|
| Y1 (2 FTE + 0.5 FTE + consultants) | $320 K | $450 K | $600 K |
| Y2 (4–6 FTE) | $600 K | $900 K | $1.4 M |
| Y3 (8–12 FTE) | $1.0 M | $1.6 M | $2.8 M |

**ESOP dilution math**: a 15% pre-seed pool plus a 5% Series A refresh implies cumulative ~20% dilution from options. Standard. Founders end up with ~50–60% post-Series A, employees collectively ~15–20%, investors ~20–30%.

**Contractor vs. FTE rule of thumb**: contractor cost ≈ 1.15–1.30 × FTE for short-term work, but lacks equity alignment. Use FTEs for anyone whose work will exceed 6 months or who must carry institutional knowledge.

---

## 14. Sustainability and Ecological Considerations

### 14.1 Comparison to conventional sunscreens

| Concern | Conventional chemical UV filters | Mineral filters | Shield Serum (enzymatic) |
|---|---|---|---|
| **Reef and aquatic toxicity** | Oxybenzone, octinoxate restricted in Hawaii, Palau, Key West | Generally lower (nano-ZnO debate continues) | Proteins biodegrade quickly; no persistent organic compounds |
| **Endocrine concerns** | Documented for several filters (Ruszkiewicz et al., 2017) | Low | None expected |
| **Environmental persistence** | Some chemical filters persist | Particulates of concern in some forms | Negligible |
| **Manufacturing footprint** | Petrochemical synthesis | Mineral extraction | Microbial fermentation (renewable carbon) |

### 14.2 Process sustainability — design choices

| Choice | Sustainability rationale |
|---|---|
| **Glycerol carbon source from biodiesel waste streams** | Crude glycerol is ~10% by weight of biodiesel output; valorizes a waste stream; lower fermentation feedstock COGS; circular-economy narrative ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8182736/)) |
| **Single-use bioreactors at pilot scale** | Eliminates CIP/SIP steam and chemical loads; per-batch water use lower; trade-off is plastic waste at end-of-life |
| **Continuous downstream (post-Series A)** | Up to 60–80% reduction in resin volume; 30% reduction in buffer use ([BioProcess International](https://www.bioprocessintl.com/process-development/driving-sustainability-in-biologics-process-development-innovative-strategies-and-technologies)) |
| **Tag-removal engineering** | Eliminates protease steps; lowers solvent and reagent burden |
| **Buffer concentrate + on-site dilution** | Reduces logistics/transport carbon footprint of shipping aqueous buffers |
| **Refillable packaging (Year 3+)** | Aluminum pump bottles + refill pouches (~70% lower plastic) |
| **End-of-life take-back program** | Mailers for empty containers; partner with TerraCycle |

### 14.3 Sustainability scorecard (target metrics)

| Metric | Year 1 target | Year 5 target |
|---|---|---|
| **Process Mass Intensity (PMI)** | <5,000 (typical biologic ~8,300; [BioProcess Int'l](https://www.bioprocessintl.com/process-development/driving-sustainability-in-biologics-process-development-innovative-strategies-and-technologies)) | <2,500 (continuous + intensification) |
| **Water use per kg active** | <5,000 L/kg | <2,000 L/kg |
| **Energy intensity (kWh / kg active)** | <8,000 | <4,000 |
| **% renewable electricity at CDMO** | ≥60% | 100% (REC or PPA) |
| **Carbon intensity (kg CO₂e / kg active)** | <500 | <200 |
| **Packaging recyclability** | ≥70% by mass | 100%; ≥30% refillable |
| **Glycerol from waste / certified sustainable source** | ≥50% | 100% |
| **Supplier audited on labor & ESG** | ≥3 critical suppliers | All Tier-1 |

### 14.4 Key collaborators

- **LCA consultants**: Sphera, Ecochain, Trayak — for ISO 14040/14044-compliant life-cycle assessment.
- **Sustainability certifications**: B Lab (B Corp), Cradle to Cradle, Climate Neutral, EcoCert (for cosmetic side), ISCC Plus (for biofeedstock chain-of-custody).
- **NGOs**: NRDC, Environmental Working Group (EWG) — engagement on ingredient transparency; long-term EWG VERIFIED certification.

### 14.5 Financial considerations — Section 14

| Item | Incremental cost (vs. baseline) | Mitigation / upside |
|---|---|---|
| Certified-sustainable glycerol (vs. crude / virgin) | $0.50–2 / kg (~$50–500 / kg active marginal at typical loading) | EIC Accelerator and B Corp signaling value; small COGS hit |
| Refillable / recycled packaging | $0.30–1.20 per unit added vs. virgin plastic | Premium price tier supports; customer LTV improves |
| Continuous bioprocessing capex (post-Series A) | $1–3 M | 30%+ operating cost reduction at commercial scale |
| LCA & certifications | $40–150 K (one-time) + $10–40 K/year | Tier-1 brand and ESG-fund eligibility |
| **Net effect at Year 5** | Net **cost-neutral to slight benefit** under continuous + B-Corp price-premium combination |

Premium pricing tied to sustainability claims (B Corp, Climate Neutral, EWG VERIFIED) typically yields **5–15% higher willingness-to-pay** in cosmetic categories; combined with EIC grants for low-emission biotech and ESG-fund LP access, the net financial effect of these sustainability investments is plausibly **positive** by Year 5.

---

## 15. Regulatory Considerations and Cost Architecture

### 15.1 Cosmetic / cosmeceutical path under MoCRA

**Modernization of Cosmetics Regulation Act (MoCRA, 2022)** — the most significant US cosmetic regulation in over 80 years ([FDA](https://www.fda.gov/cosmetics/cosmetics-laws-regulations/modernization-cosmetics-regulation-act-2022-mocra)).

| Requirement | Detail | Status |
|---|---|---|
| **Facility registration** | All manufacturers register with FDA; biennial renewal | Active since July 1, 2024 |
| **Product listing** | Each marketed product listed with ingredient panel; annual updates | Active since July 1, 2024 ([Morgan Lewis](https://www.morganlewis.com/pubs/2024/01/register-list-report-repeat-fda-clarifies-mocra-requirements)) |
| **Safety substantiation** | Responsible Person maintains records demonstrating safety of cosmetic and ingredients | Active since Dec 29, 2023 |
| **Adverse event reporting** | Serious adverse events reported within 15 business days | Active |
| **GMP (Good Manufacturing Practice)** | FDA rule pending; final expected ~Dec 2025 | Pending |
| **Fragrance allergen disclosure** | FDA list pending | Delayed |
| **Responsible Person on label** | Name + address on packaging | Required since Dec 29, 2024 |

**What counts as a permissible cosmetic claim** (per current FDA enforcement):

- ✅ "Helps reduce the appearance of photoaging."
- ✅ "Supports the skin's natural antioxidant defense."
- ✅ "Promotes a more even, radiant complexion."
- ❌ "Prevents skin cancer" — drug claim.
- ❌ "Repairs DNA damage" — drug claim.
- ❌ "Reduces actinic keratosis lesions" — drug claim.
- ⚠️ "Restores enzymatic antioxidant activity" — borderline; FDA may interpret as structure/function drug claim.

**Cosmetic path budget (lean → ambitious):**

| Tier | Total cost to launch + Year-1 ops | What you get |
|---|---|---|
| **Micro / indie** | $100–250 K | Private label, minimal testing, niche e-commerce |
| **Indie brand** | $250 K–$1 M | Custom formulation, HRIPT, basic safety substantiation, modest retail |
| **Premium cosmetic** | $1–2 M | Clinical testing, robust safety dossier, dermatologist channel + selective specialty retail |
| **Clinical cosmeceutical (target tier)** | $1.5–5 M | Full safety dossier + multiple SKUs + clinical evidence package + selective MD-channel + DTC ([Carrara Advisory](https://carrara-advisory.com/articles/how-much-it-really-costs-to-launch-a-beauty-brand)) |

**Specific MoCRA-compliance line items:**

| Activity | Cost |
|---|---|
| Facility registration (FDA portal) | $0 (FDA fee-free) |
| Product listing | $0 |
| Safety substantiation dossier (toxicology, stability, irritation/sensitization) | $30–150 K per product |
| HRIPT / RIPT (50–100 panelists) | $20–60 K ([Evalulab](https://www.evalulab.com/en/safety-studies/hript-test/)) |
| In-use HUT (50–300 panelists, diary) | $15–80 K |
| In-vivo SPF (if SPF claim made) | $8–25 K |
| Stability testing (ICH-compliant, 12-month accelerated) | $5–20 K |
| Microbiological challenge test (preservative efficacy) | $3–8 K |

### 15.2 Drug / biologic path — "Shield Rx"

If structure/function claims (DNA repair, cancer prevention) are made, the product is a drug and likely a biologic (topical recombinant protein). Pathway:

- **IND-enabling preclinical**: tox (GLP rat + minipig dermal), pharmacokinetics, immunogenicity, GLP-tox stability — ~$3–10 M, 1–2 years.
- **Phase I (safety, healthy volunteers + first-in-patient)**: ~$4–8 M, 1–2 years.
- **Phase II (efficacy / dose-finding, e.g., actinic keratosis or melanoma prevention in MC1R-deficient cohort)**: ~$10–30 M, 1–3 years.
- **Phase III (pivotal)**: ~$30–80 M, 2–5 years.
- **BLA filing + FDA review**: ~$3–5 M, 12 months (priority review possible).

**Industry-wide cost benchmarks:**

- DiMasi et al. (2016): **$2.558 B capitalized cost** per approved drug ([PubMed](https://pubmed.ncbi.nlm.nih.gov/26928437/)).
- HHS ASPE (small-biotech cohort): **$172.7 M out-of-pocket; $879.3 M failure-adjusted** ([ASPE](https://aspe.hhs.gov/reports/drug-development)).
- Lean topical biologic with focused indication: **$25–60 M direct** through BLA, 7–10 years ([DevineBio](https://www.devinebio.com/drug-development-cost)).

Cumulative success probability (Phase I to approval) for novel agents is < 10%; topical biologic with prior human-volunteer safety data (Chen et al., 2016) and strong mechanism may run modestly higher.

### 15.3 Regulatory decision tree

```
                         ┌─ "Improves appearance of photoaging" ─┐
                         │  Antioxidant enzymes only             │  → COSMETIC (MoCRA)
                         │  No SPF claim                          │     $1.5–5 M to launch
                         └────────────────────────────────────────┘

  Claim language?  ───────┬─ "SPF X / broad spectrum UV protection" ┐
                         │  +/- enzyme components                   │  → OTC drug (sunscreen monograph)
                         │                                          │     + cosmetic enzyme = COMBO
                         │                                          │     $3–8 M to launch
                         └─────────────────────────────────────────┘

                         ┌─ "Reduces actinic keratosis" or          ┐
                         │  "Prevents skin cancer" or               │  → BIOLOGIC DRUG (BLA)
                         │  "Repairs DNA damage"                    │     $25–60 M lean / $200+ M failure-adjusted
                         └──────────────────────────────────────────┘

                         ┌─ Astronaut / military operational use   ┐
                         │  with IRB-approved investigator studies │  → Investigational use under IND
                         │                                          │     Path-dependent; partner program
                         └──────────────────────────────────────────┘
```

### 15.4 Recommended hybrid strategy

1. **Year 0–3: cosmetic SKUs only.** Build revenue, safety record, manufacturing maturity.
2. **Year 2–4: open Pre-IND meeting** with FDA Office of Tissues and Advanced Therapies (OTAT) for "Shield Rx" preventive biologic in MC1R-deficient or post-melanoma cohort.
3. **Year 4–6: IND-enabling preclinical** funded by SBIR Phase IIB, NCI R-series, and seed/Series A capital.
4. **Year 5–8: Phase I + early Phase II.** Cosmetic cash-flow business co-funds (or spin-out the drug program if needed).
5. **Year 8+: Phase III decision point.** Likely requires Series B+ or partnership with a derm-focused pharma (Galderma, Almirall, Mayne).

### 15.5 Key collaborators

- **Regulatory consultants**: NDA Partners, ToxStrategies, IQVIA Cosmetics & OTC, Knoell.
- **FDA**: Office of Cosmetics (CFSAN for cosmetic); OTAT for biologic-drug planning; Office of Combination Products if SPF + biologic hybrid.
- **EMA**: corresponding EU regulatory pathway via subsidiary; UK MHRA post-Brexit.
- **Clinical trial networks**: NCI Skin Cancer SPORE consortia; HMRC; Veterans Affairs Cooperative Studies Program.

### 15.6 Financial considerations — Section 15

| Pathway | Years 1–3 spend | Years 4–7 spend |
|---|---|---|
| Cosmetic only (Shield Daily + Pro) | $1.5–5 M | $5–15 M (scale-up & launches) |
| OTC drug + cosmetic (SPF claim) | $3–8 M | $10–25 M |
| Biologic drug (Shield Rx) – lean | $5–10 M (preclinical + Phase I) | $20–50 M (Phase II–III) |
| Biologic drug (Shield Rx) – industry-typical | $10–25 M | $200–800 M (failure-adjusted) |

**Recommendation**: cosmetic-first, drug-optional. The cosmetic path is the venture's profitable foundation; the drug path is the upside option that strategics will pay for.

---

## 16. IP, Patents, and Literature Scan

### 16.1 Patent landscape — prior art and FTO

**Superoxide dismutase**

- ~**180 issued patents** on SOD-related applications since 1976 ([Longdom Review](https://www.longdom.org/open-access/industrial-production-of-superoxide-dismutase-sod-a-mini-review-36663.html)); most composition-of-matter patents long-expired.
- Notable: **US 5,788,961** (novel SOD composition), **US 2003/0064494** (autoclavable SOD isozyme for cosmetics) — both reference points for prior art.
- **Freedom-to-operate (FTO)**: human Cu/Zn-SOD sequence is public; co-expression with yCCS (Ahl et al., 2004) is published; TAT fusion (Chen et al., 2016) is published — likely FTO-clean for the base T-SOD. Novel CPP designs and combination formulations are patentable.

**DNA repair enzymes / photolyase**

- First photolyase patent: 1988; rich subsequent IP landscape ([PMC Photolyase Review](https://pmc.ncbi.nlm.nih.gov/articles/PMC9505440/)).
- Notable issued patents:
  - **US 10,124,044 B2** — "Photolyase for reducing subclinical field cancerization" ([Justia](https://patents.justia.com/patent/10124044)); core photolyase + photoprotection use claim.
  - **US 8,962,571 B2** — "Method for repairing DNA damage in keratinocytes" via CPP-mediated delivery ([Google Patents](https://patents.google.com/patent/US8962571B2/en)).
- **AGI Dermatics** legacy (acquired by Roche) holds substantial IP on liposome-encapsulated photolyase delivery; products include Remergent and licensees.
- **FTO action item**: a formal FTO opinion on photolyase + CPP + topical cosmetic delivery is **mandatory** before initiating the photolyase arm of the program (estimated $40–120 K).

**MC1R agonists (competitive / adjacent space)**

- **Clinuvel**: extensive afamelanotide and implant-delivery patents; composition-of-matter largely expired; formulation/indication patents maintain protection.
- **MGH / Harvard Fisher lab**: SIK inhibitor IP for UV-independent topical melanogenesis (PMC 2017).
- **Palatin**: bremelanotide / PT-141 IP (different indication, MC1R/4R dual agonist).

**Bio-cosmetics in general**

- European bio-cosmetic patent filings **doubled in 5 years** ([Life Sciences IP Review](https://www.lifesciencesipreview.com/europe/patent-applications-for-bio-cosmetics-double-in-five-years)) — active IP landscape, but plenty of white space at the multi-enzyme cascade + CPP delivery + formulation level.

### 16.2 Key supporting literature

| Topic | Key references |
|---|---|
| **TAT-SOD human pilot study** | Chen X. et al. 2016 — topical TAT-SOD reduces UVB-induced erythema and sunburn cells; *Eur. J. Pharm. Biopharm.* 107:286-294 (Ingram, 2025 Ref 4) |
| **yCCS for metallation** | Ahl I.-M. et al. 2004 — *Protein Expr. Purif.* 37:311-319 |
| **Industrial *E. coli* SOD production** | Marisch K. et al. 2013 — *Microb. Cell Fact.* 12:58; Gopal & Elumalai 2017 — *J. Probiot. Health* 5:3 |
| **Antioxidants in sunscreens** | Jesus A. et al. 2023 — *Antioxidants* 12:138 |
| **DNA repair enzymes / photolyase therapeutic** | PMC reviews 2022; clinical trials showing ≥50% AK reduction with sunscreen + photolyase |
| **Chemical UV filter toxicity** | Ruszkiewicz J. et al. 2017 — *Toxicol. Rep.* 4:245-259 |
| **Glycerol valorization (biodiesel waste)** | Published LCA reviews (PMC; University of Manchester open-access LCA paper) |
| **MC1R / SIK pathway** | Mujahid N. et al. *Cell Reports* 2017; MGH 2021 NNT findings |
| **Pilot/cabin-crew melanoma** | Sanlorenzo M. et al. 2015 — *JAMA Dermatology* meta-analysis |
| **Patagonia / steward-ownership** | Patagonia public ownership statement (2022); Columbia Law School Blue Sky; AALS PBC Guidebook |
| **MoCRA** | FDA MoCRA portal; Morgan Lewis 2024 analysis; Wiley Law 2024 alert |
| **AI protein design** | BoltzGen (Stärk et al. 2025); RFdiffusion (Baker et al. 2023, *Nature*); AlphaFold3 (Abramson et al. 2024, *Nature*); ESM3 (EvolutionaryScale 2024) |

### 16.3 IP strategy

| Priority | Filing type | Rationale | Estimated cost |
|---|---|---|---|
| **1** | Provisional patent: novel CPP–enzyme fusion sequences (engineered TAT alternatives + multi-enzyme cassettes) | Composition-of-matter on engineered fusions is the most defensible asset | $8–15 K each |
| **2** | Provisional patent: combination formulation (SOD + catalase + photolyase + CPP topical matrix; stability-enhancing excipient set) | Formulation patents are key for cosmetic moat | $8–15 K each |
| **3** | Provisional patent: process innovations (tag-removal scheme, continuous IMAC + desalt train, fed-batch enzyme co-expression scheme) | Backs up trade-secret with patent option | $8–15 K each |
| **4** | International PCT filing at month 12 of each provisional | Preserves global option | $8–15 K each + ~$15–30 K per national entry |
| **5** | Maintain trade secrets on (a) fermentation media composition, (b) downstream process step parameters, (c) cell-bank QC | Trade secrets are cheaper and infinite-duration when feasible | Internal cost only |
| **6** | Defensive: monitor and oppose competitor filings in photolyase + CPP space | Routine | $20–60 K/year IP-watch services |

**Total Year 1–3 IP budget (medium case)**: 4–6 provisionals + 2–3 PCTs + FTO opinions + monitoring = **$200–500 K**.

### 16.4 Key collaborators

- **Patent counsel**: Wilson Sonsini Goodrich & Rosati (biotech/cosmetic experience), Fish & Richardson, Cooley, Mintz Levin.
- **Direct in-licensing counsel and patent brokers**: external IP attorneys with experience structuring exclusive-field licenses from academic medical centers for the MC1R / SIK-inhibitor program, if pursued. Engagements with academic tech-transfer offices (e.g., MGH Office of Technology Development for SIK-inhibitor IP) will be transactional — license deals only, not co-employment or shared-space arrangements.
- **IP analytics**: Patsnap, PatBase, IPRoximity for landscape mapping and FTO scoping.

### 16.5 Financial considerations — Section 16

| Item | Cost (Year 1–3) |
|---|---|
| Patent drafting, filing, prosecution (4–6 provisionals + PCT) | $80–200 K |
| FTO opinions (photolyase + CPP + delivery) | $40–120 K |
| Patent monitoring / opposition tracking | $30–80 K |
| In-licensing (e.g., MC1R / SIK option) — contingent | $50–500 K (option fees) |
| Trademark filings (Helios, Shield Serum, US + key EU) | $10–25 K |
| **Section 16 subtotal** | **$210–925 K over 3 years** |

---

## Consolidated Three-Year Budget (Medium Scenario)

| Section | Year 1 ($K) | Year 2 ($K) | Year 3 ($K) | 3-yr Total ($K) |
|---|---|---|---|---|
| §2 Product R&D (concept, in vitro, formulation) | 200 | 250 | 200 | 650 |
| §3 Protein design (AI + Nuclera + biophysics) | 350 | 400 | 250 | 1,000 |
| §4 Company formation, regulatory consult | 80 | 60 | 60 | 200 |
| §5 Bioprocess CDMO (pilot → cGMP) | 100 | 500 | 800 | 1,400 |
| §10 Brand, marketing, launch ops | 30 | 100 | 400 | 530 |
| §13 People (all roles) | 450 | 900 | 1,600 | 2,950 |
| §14 Sustainability + LCA | 30 | 40 | 80 | 150 |
| §15 Regulatory + safety substantiation (HRIPT, SPF, stability) | 50 | 150 | 250 | 450 |
| §16 IP + FTO + trademarks | 80 | 100 | 80 | 260 |
| Contingency (15%) | 165 | 310 | 488 | 963 |
| **Total operating spend** | **1,315** | **2,390** | **3,738** | **$7,553 K** |

**Match to funding sources** (medium scenario, from §8.6): grants ($2.5 M) + F&F ($0.5 M) + seed VC ($3 M) + foundations + strategic = **$7.5 M**, with ~$0.1 M operating buffer.

---

## Reference List

References combine the base report (Ingram, 2025) bibliography with new sources used in Sections 2–16. URLs are linked inline above; this list consolidates them.

### Base report references (carried forward, Ingram 2025)

1. Ahl, I.-M., Lindberg, M.J. and Tibell, L.A.E. (2004) "Coexpression of yeast copper chaperone (yCCS) and CuZn-superoxide dismutases in *Escherichia coli* yields protein with high copper contents," *Protein Expression and Purification*, 37(2), 311–319. https://doi.org/10.1016/j.pep.2004.06.006
2. Arab, B. et al. (2025) "Manipulating intracellular oxidative conditions to enhance porphyrin production in *Escherichia coli*," *Bioengineering*, 12(1), 83. https://doi.org/10.3390/bioengineering12010083
3. Bafana, A. et al. (2011) "Superoxide dismutase: an industrial perspective," *Crit. Rev. Biotechnol.*, 31(1), 65–76. https://doi.org/10.3109/07388551.2010.490937
4. Chen, X. et al. (2016) "Topical application of superoxide dismutase mediated by HIV-TAT peptide attenuates UVB-induced damages in human skin," *Eur. J. Pharm. Biopharm.*, 107, 286–294. https://doi.org/10.1016/j.ejpb.2016.07.023
5. Gopal, R.K. and Elumalai, S. (2017) "Industrial production of superoxide dismutase: a mini review," *J. Probiotics & Health*, 5(3), 1–5.
6. Hamanaka, H., Miyachi, Y. and Imamura, S. (1990) "Photoprotective effect of topically applied superoxide dismutase on sunburn reaction in comparison with sunscreen," *J. Dermatol.*, 17(10), 595–598.
7. Islam, M.N. et al. (2022) "Superoxide dismutase: an updated review on its health benefits and industrial applications," *Crit. Rev. Food Sci. Nutr.*, 62(26), 7282–7300.
8. Jesus, A. et al. (2023) "Antioxidants in sunscreens: which and what for?," *Antioxidants*, 12(1), 138. https://doi.org/10.3390/antiox12010138
9. Kopp, J. et al. (2018) "Impact of glycerol as carbon source onto specific sugar and inducer uptake rates and inclusion body productivity in *E. coli* BL21(DE3)," *Bioengineering*, 5(1), 1.
10. Marisch, K. et al. (2013) "Evaluation of three industrial *Escherichia coli* strains in fed-batch cultivations during high-level SOD protein production," *Microbial Cell Factories*, 12(1), 58.
11. Ruszkiewicz, J.A. et al. (2017) "Neurotoxic effect of active ingredients in sunscreen products: a contemporary review," *Toxicol. Rep.*, 4, 245–259.
12. Tachu, B.J. et al. (2017) "An easy method for bacterial expression and purification of wild-type and mutant superoxide dismutase 1 (SOD1)," *Protein Expr. Purif.*, 134, 63–71.
13. Velez-Suberbie, M.L. et al. (2018) "High throughput automated microbial bioreactor system used for clone selection and rapid scale-down process optimization," *Biotechnology Progress*, 34(1), 58–68.
14. Yao, R. et al. (2016) "Elucidation of the co-metabolism of glycerol and glucose in *Escherichia coli* by genetic engineering, transcription profiling, and 13C metabolic flux analysis," *Biotechnol. Biofuels*, 9(1), 175.
15. Zhao, Y. et al. (2022) "Production of a novel superoxide dismutase by *Escherichia coli* and *Pichia pastoris* and analysis of the thermal stability of the enzyme," *Front. Nutr.*, 9, 850824.
16. Bafana, A. et al. (2011) "The basic and applied aspects of superoxide dismutase," *J. Mol. Catal. B: Enzymatic*, 68(2), 129–138.
17. Doran, P.M. *Bioprocess Engineering Principles*, Academic Press, 2nd ed.
18. Ingram, R. (2025) *Production of Superoxide Dismutase in* Escherichia coli *for Use in Bioactive Sunscreen*. Bioengineering process-design report, 2025.

### New references for Sections 2–16

19. [Grand View Research — Global Sun Care Market Report](https://www.grandviewresearch.com/industry-analysis/sun-care-products-market-report)
20. [Grand View Research — US Sun Care Market](https://www.grandviewresearch.com/industry-analysis/us-sun-care-market)
21. [Fortune Business Insights — Skin Care Market](https://www.fortunebusinessinsights.com/skin-care-market-102544)
22. [Fortune Business Insights — Cosmetics Market](https://www.fortunebusinessinsights.com/cosmetics-market-102614)
23. [Mordor Intelligence — Personal Care Products Market](https://www.mordorintelligence.com/industry-reports/personal-care-products-market)
24. [Market.us — US Mineral Sunscreen Market](https://market.us/report/us-mineral-sunscreen-market/)
25. [Skin Cancer Foundation — Facts & Statistics](https://www.skincancer.org/skin-cancer-information/skin-cancer-facts/)
26. [NCI SEER — Melanoma Statistics](https://seer.cancer.gov/statfacts/html/melan.html)
27. [AIM at Melanoma Foundation — Facts & Statistics](https://www.aimatmelanoma.org/facts-statistics/)
28. [Cure Melanoma — 100,000 invasive diagnoses in 2024](https://www.curemelanoma.org/blog/100000-americans-estimated-to-be-diagnosed-with-invasive-melanoma-in-2024)
29. [Future Market Insights — Suncare Products Market](https://www.futuremarketinsights.com/reports/suncare-products-market)
30. [Grand View Research — Clean Beauty Market](https://www.grandviewresearch.com/industry-analysis/clean-beauty-market-report)
31. [Life Sciences IP Review — Bio-Cosmetic Patents Double](https://www.lifesciencesipreview.com/europe/patent-applications-for-bio-cosmetics-double-in-five-years)
32. [Nuclera — eProtein Discovery Technology](https://www.nuclera.com/technology/)
33. [Nuclera — System Overview](https://www.nuclera.com/system/)
34. [Nuclera — Software/Cartridge](https://www.nuclera.com/system/software/)
35. [Nuclera — Membrane Protein Workflow Expansion](https://www.nuclera.com/nuclera-expands-eprotein-discovery-with-new-membrane-protein-workflow/)
36. [MIT News — BoltzGen launch (Oct 2025)](https://news.mit.edu/2025/mit-scientists-debut-generative-ai-model-that-could-create-molecules-addressing-hard-to-treat-diseases-1125)
37. [BoltzGen paper (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12697729/)
38. [MIT JCLINIC — BoltzGen](https://jclinic.mit.edu/boltzgen/)
39. [Baker Lab — RFdiffusion (*Nature*, 2023)](https://www.bakerlab.org/2023/07/11/diffusion-model-for-protein-design/)
40. [AlphaFold3 / DeepMind review (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11788754/)
41. [FDA — MoCRA Overview](https://www.fda.gov/cosmetics/cosmetics-laws-regulations/modernization-cosmetics-regulation-act-2022-mocra)
42. [Morgan Lewis — Register, List, Report, Repeat: MoCRA](https://www.morganlewis.com/pubs/2024/01/register-list-report-repeat-fda-clarifies-mocra-requirements)
43. [Wiley Law — MoCRA Compliance Alert](https://www.wiley.law/alert-Times-Up-Cosmetic-Facilities-Must-Comply-With-FDAs-New-Registration-Requirements-by-July-1)
44. [H2 Compliance — MoCRA 2022](https://h2compliance.com/mocra-2022-modernization-cosmetics-regulation/)
45. [DiMasi J. et al. 2016 — Drug Development Cost (PubMed)](https://pubmed.ncbi.nlm.nih.gov/26928437/)
46. [HHS ASPE — Drug Development Costs](https://aspe.hhs.gov/reports/drug-development)
47. [Patheon / industry — Drug Development Phases](https://www.patheon.com/us/en/insights-resources/blog/drug-development-phases.html)
48. [DevineBio — Drug Development Cost (lean-case analysis)](https://www.devinebio.com/drug-development-cost)
49. [NIH SEED — SBIR/STTR Program Basics](https://seed.nih.gov/small-business-funding/small-business-program-basics/understanding-sbir-sttr)
50. [SBIR.gov — Eligibility](https://www.sbir.gov/tutorials/program-basics/tutorial-2)
51. [SBIR.gov — Preparing a Proposal](https://www.sbir.gov/tutorials/preparing-proposal/tutorial-4)
52. [USC SBIR/STTR Overview](https://rii.usc.edu/wp-content/uploads/sites/5/2023/10/SBIR-STTR-General-Overview_USC.pdf)
53. [LinkedIn Macolini — 2024 NIH SBIR Success Rate Update](https://www.linkedin.com/posts/kirk-macolini-25148b12_nih-sbir-sttr-activity-7328164071042686976-fsG7)
54. [European Innovation Council — EIC Accelerator](https://eic.ec.europa.eu/eic-funding-opportunities/eic-accelerator_en)
55. [EIC — 2024 Accelerator Round Results (Feb 2025)](https://eic.ec.europa.eu/news/eic-accelerator-71-companies-selected-most-competitive-funding-round-so-far-2025-02-17_en)
56. [ERRIN — EIC Accelerator 2025 Application](https://errin.eu/calls/eic-accelerator-2025-short-application)
57. [EU Funding Portal — Eurostars](https://eufundingportal.eu/eurostars/)
58. [Sanlorenzo M. et al. 2015 — Pilots Melanoma Meta-Analysis (JAMA Oncology commentary)](https://jamanetwork.com/journals/jamaoncology/fullarticle/2293944)
59. [Sanlorenzo M. et al. 2015 — UV Through Cockpit Windshields (JAMA Dermatology)](https://jamanetwork.com/journals/jamadermatology/fullarticle/2019958)
60. [PMC 2017 — Skin Cancer in the US Military Systematic Review](https://pmc.ncbi.nlm.nih.gov/articles/PMC7262574/)
61. [US Medicine — Military Skin Cancer Risk](https://www.usmedicine.com/clinical-topics/cancer/which-military-personnel-are-most-at-risk-of-skin-cancer-study-has-answers/)
62. [Cure Melanoma — Military Community](https://www.curemelanoma.org/blog/melanoma-risk-in-the-military-community)
63. [NASA SRAG — Space Radiation](https://srag.jsc.nasa.gov/spaceradiation/why/why.cfm)
64. [Sensaweb — Apollo Mission Skin Doses](https://sensaweb.com.au/2023/10/16/safeguarding-astronauts/)
65. [Colorado State / NASA — Long-Duration Mission Radiation Modeling](https://cvmbs.source.colostate.edu/researchers-uncover-new-clues-to-predict-the-risks-astronauts-will-face-from-space-radiation-on-long-duration-missions/)
66. [Axios Salt Lake City — Utah Melanoma Rate](https://www.axios.com/local/salt-lake-city/2024/07/01/utah-melanoma-rate-skin-cancer-sun-screen)
67. [Utah IBIS — Melanoma Indicator](https://ibis.utah.gov/ibisph-view/indicator/complete_profile/MelSkiDea.html)
68. [Healthgrades — Highest-Incidence US States](https://resources.healthgrades.com/right-care/melanoma/10-states-with-the-highest-incidence-of-melanoma)
69. [Mujahid N. et al. 2017 — SIK Inhibitor Cell Reports (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC5549921/)
70. [MGH Press Release 2021 — NNT Pathway](https://www.massgeneral.org/news/press-release/Biochemical-pathway-to-skin-darkening-holds-implications-for-prevention-of-skin-cancers)
71. [Clinuvel — Scenesse (Afamelanotide)](https://www.clinuvel.com/pharmaceuticals/products/scenessenon-professional/)
72. [FDA — Scenesse Label (2024)](https://www.accessdata.fda.gov/drugsatfda_docs/label/2024/210797s007lbl.pdf)
73. [Patagonia — Ownership Statement (2022)](https://www.patagonia.com/ownership/)
74. [Verfassungsblog — Patagonia Ownership Analysis](https://verfassungsblog.de/the-transfer-of-ownership-in-the-patagonia-case/)
75. [Columbia Law School Blue Sky — Steward Ownership / Golden Share](https://clsbluesky.law.columbia.edu/2021/05/10/private-ordering-in-social-enterprise-new-corporate-structures-for-mission-commitment/)
76. [AALS — PBC Guidebook](https://clinical.aals.org/wp-content/uploads/sites/3/2021/05/43390912-13.pdf)
77. [Delaware Code Title 8 §362 — Public Benefit Corporation Statute](https://delcode.delaware.gov/title8/c001/sc15/)
78. [Carta — Option Pool Sizing](https://carta.com/learn/startups/equity-management/option-pool/)
79. [Mordor Intelligence — GMP *E. coli* CDMO Market](https://www.mordorintelligence.com/industry-reports/gmp-protein-e-coli-contract-manufacturing-market)
80. [Sigma-Aldrich — Ni Sepharose Excel Pricing](https://www.sigmaaldrich.com/US/en/product/sigma/ge17371201)
81. [Genesee Scientific — Cytiva Ni Sepharose Excel](https://www.geneseesci.com/product/cytiva-ni-sepharose-excel/)
82. [Carrara Advisory — Cost to Launch a Beauty Brand](https://carrara-advisory.com/articles/how-much-it-really-costs-to-launch-a-beauty-brand)
83. [Evalulab — HRIPT Test Description](https://www.evalulab.com/en/safety-studies/hript-test/)
84. [BioProcess International — Driving Sustainability in Biologics](https://www.bioprocessintl.com/process-development/driving-sustainability-in-biologics-process-development-innovative-strategies-and-technologies)
85. [ACS J. Org. Chem. — PMI in Peptide Manufacturing](https://pubs.acs.org/doi/10.1021/acs.joc.3c01494)
86. [PMC — Glycerol Valorization from Biodiesel Waste](https://pmc.ncbi.nlm.nih.gov/articles/PMC8182736/)
87. [PMC — Photolyase Review (2022)](https://pmc.ncbi.nlm.nih.gov/articles/PMC9505440/)
88. [Justia — US 10,124,044 B2 (Photolyase Patent)](https://patents.justia.com/patent/10124044)
89. [Google Patents — US 8,962,571 B2 (CPP-DNA Repair)](https://patents.google.com/patent/US8962571B2/en)
90. [Google Patents — US 5,788,961 (SOD Composition)](https://patents.google.com/patent/US5788961A/en)
91. [Longdom — Industrial Production of SOD: Mini Review](https://www.longdom.org/open-access/industrial-production-of-superoxide-dismutase-sod-a-mini-review-36663.html)
92. [PayScale — CSO Biotech Salary](https://www.payscale.com/research/US/Job=Chief_Scientific_Officer_(CSO)/Salary/10ed8dfc/Biotechnology)
93. [Paraform — Founding CSO Salary](https://www.paraform.com/blog/what-is-a-founding-chief-scientific-officer-job-overview-and-salary)
94. [ZipRecruiter — Director Regulatory Affairs Salary](https://www.ziprecruiter.com/Salaries/Director-Regulatory-Affairs-Salary)
95. [Centre for Cruelty-Free Testing — HRIPT Costs](https://centreforcrueltyfreetesting.com/products/human-repeat-insult-patch-testhript)
96. [PMC — Global Melanoma Patterns](https://pmc.ncbi.nlm.nih.gov/articles/PMC11745855/)
97. [PreVeil — SBIR Funding Caps](https://www.preveil.com/blog/sbir-funding/)
98. [Human Specific Research — Drug Discovery Realities](https://humanspecificresearch.org/the-harsh-reality-of-drug-discovery-and-development/)
99. [University of Manchester — Glycerol LCA](https://research.manchester.ac.uk/en/publications/evaluating-the-environmental-impact-of-crude-glycerol-purificatio/)
100. [Yahoo Finance — Sun Care Products Market Report Summary](https://finance.yahoo.com/news/sun-care-products-market-research-090200419.html)

---

## Appendix A — Acronyms and Glossary

This appendix lists every acronym and specialised term used in the body of the report, with a short definition. Entries are alphabetised. Where a term has both a scientific and a business meaning, both senses are provided.

### A

- **AAD** — American Academy of Dermatology; the largest US professional society of dermatologists, and a primary venue for clinical-channel marketing and KOL engagement.
- **ABCB5** — ATP-binding cassette sub-family B member 5; a melanocyte-associated multi-drug transporter, named here as a candidate target for the optional membrane-protein workflow on Nuclera.
- **AGI Dermatics** — a former US biotechnology company that developed early photolyase-containing sunscreen products; its patent estate (subsequently acquired by Roche-related entities) is part of the photolyase freedom-to-operate landscape.
- **AIM at Melanoma** — a US melanoma patient-advocacy and education foundation, named as a partnership target for awareness campaigns.
- **AlphaFold3** — the third-generation deep-learning protein-structure-prediction model from Google DeepMind; used here for structure-based scoring of designed enzyme and CPP-fusion variants.
- **Ambr® 15** — a parallel microreactor platform (10–15 mL working volume, 24–48 reactors per system) from Sartorius, used for high-throughput strain and fermentation-condition screening.
- **AK** — actinic keratosis; a pre-cancerous skin lesion caused by chronic UV damage and an FDA-recognised endpoint for some prevention indications.
- **ÄKTA PCC** — "Periodic Counter-Current" continuous-chromatography platform from Cytiva; a candidate technology for downstream-purification scale-up.
- **ALPA** — Air Line Pilots Association; the principal North American pilot union, named as an occupational-segment partner.

### B

- **BAA** — Broad Agency Announcement; a DoD contracting vehicle for unsolicited research proposals.
- **BLA** — Biologics License Application; the FDA submission required for marketing approval of a biological drug.
- **Boltz-2** — an open-source protein-ligand binding-affinity prediction model from MIT, complementary to BoltzGen.
- **BoltzGen** — an open-source, all-atom generative protein-design model released by MIT in October 2025; used here for de novo design of CPP-fusion variants and peptide binders.

### C

- **CAGR** — Compound Annual Growth Rate.
- **CAMI** — Civil Aerospace Medical Institute; the FAA medical-research arm in Oklahoma City, named as an aviation-segment partner.
- **CAPEX** — capital expenditure; one-time investments in equipment, facilities, or infrastructure (distinguished from OPEX throughout the financial-consideration blocks).
- **CDM** — cell dry mass; a standard fermentation-yield denominator.
- **CDMO** — Contract Development and Manufacturing Organisation; a company that performs process development and contract manufacturing under cGMP.
- **CFPS** — cell-free protein synthesis; an in-vitro protein-production system that does not require living cells, used by Nuclera.
- **cGMP** — current Good Manufacturing Practice; the FDA quality-system standard required for commercial drug and certain cosmetic manufacturing.
- **CIP** — Clean-In-Place; an automated cleaning protocol for fermentation and chromatography equipment.
- **CMC** — Chemistry, Manufacturing, and Controls; the FDA submission module that describes manufacturing process, quality controls, and specifications.
- **COGS** — Cost of Goods Sold.
- **CPD** — cyclobutane pyrimidine dimer; the most common DNA photoproduct caused by UV-B exposure, and the substrate of photolyase.
- **CPP** — cell-penetrating peptide; a short peptide sequence (e.g., TAT, R9, Penetratin) that enables intracellular delivery of fused cargo proteins.
- **CRO** — Contract Research Organisation; a company that performs research, preclinical, or clinical work on contract.
- **CSO** — Chief Scientific Officer.
- **CTA** — Clinical Trial Application; the EU equivalent of a US IND.
- **Cu/Zn-SOD** — copper-zinc superoxide dismutase; the cytosolic isoform of SOD that is the lead enzyme of the Shield platform.

### D

- **DBTL** — Design–Build–Test–Learn; the iterative engineering loop that structures the protein-engineering workflow (§3).
- **DCFH-DA** — 2',7'-dichlorodihydrofluorescein diacetate; a fluorogenic intracellular-ROS reporter dye used in mechanistic assays.
- **DHS** — Department of Homeland Security (US); listed here as a potential occupational-customer agency.
- **DMF** — digital microfluidics, also known as electrowetting-on-dielectric (EWOD); the lab-on-chip technology used by the Nuclera system.
- **DoD** — Department of Defense (US); a primary non-dilutive funding source via DoD SBIR and DHA programmes.
- **DPI** — dollars per kilogram of product; used here as the unit of cost-per-kg analysis of T-SOD.
- **DTC** — direct-to-consumer; a sales channel.
- **DSF** — differential scanning fluorimetry (also "Thermofluor"); a technique for measuring protein thermal-melting temperature (T<sub>m</sub>).
- **DSP** — downstream processing; the purification and formulation steps that follow fermentation.

### E

- **EGT** — ergothioneine; a naturally occurring hyper-antioxidant, named as a component of Neova's SILC SHEER 2.0 formulation.
- **EHS** — Environment, Health, and Safety.
- **EIC** — European Innovation Council; the EU's flagship innovation-funding body, operator of the EIC Accelerator and EIC Pathfinder programmes.
- **EIN** — Employer Identification Number; the US federal tax-ID number for a company.
- **EOR** — Employer of Record; a service that legally employs workers on behalf of a company in a foreign jurisdiction.
- **EPP** — erythropoietic protoporphyria; a rare genetic photosensitivity disorder for which Clinuvel's Scenesse (afamelanotide) is approved.
- **ESOP** — Employee Stock Ownership Plan (US-specific) or Employee Stock Option Plan (common usage); see also EOT (Employee Ownership Trust).
- **EOT** — Employee Ownership Trust; a UK/US legal vehicle that holds company shares for the long-term benefit of employees, central to the steward-ownership glide path (§12).
- **ESA** — European Space Agency.
- **EVA** — Extra-Vehicular Activity; spacewalk operations, named as a Shield Space SKU application.
- **EWOD** — see DMF.

### F

- **F&F** — friends-and-family (financing round); typically the earliest pre-seed capital, often raised on SAFE notes.
- **FAA** — Federal Aviation Administration (US).
- **FDA** — Food and Drug Administration (US); regulator of drugs, biologics, devices, and (under MoCRA) cosmetics.
- **FTE** — full-time equivalent; the unit of staffing intensity used in the financial-consideration blocks.
- **FTO** — freedom to operate; the patent-law assessment of whether a product can be made and sold without infringing third-party IP.

### G

- **GAG** — glycosaminoglycan; the cell-surface polysaccharide family that initiates CPP-mediated cellular uptake.
- **GDPR** — General Data Protection Regulation; the EU data-protection law, relevant to DTC e-commerce in EU markets.
- **GLP** — Good Laboratory Practice; the FDA quality-system standard for non-clinical safety studies.
- **GMP** — see cGMP.
- **GPx** — glutathione peroxidase; the selenocysteine-containing enzyme that intercepts lipid hydroperoxides in the antioxidant cascade.

### H

- **HCP** — host-cell protein; residual *E. coli* protein content in the purified product, a regulated impurity.
- **HCR** — host-cell reactivation; a cellular assay for measuring repair of UV-damaged reporter plasmids by photolyase or other DNA-repair enzymes.
- **HiTrap** / **HisTrap** — pre-packed affinity-chromatography cartridges from Cytiva for desalting and IMAC, respectively.
- **HRIPT** — Human Repeat Insult Patch Test; the standard cosmetic-safety substantiation study (typically n=50–200, 9 induction + 1 challenge applications) required for MoCRA dossiers.

### I

- **ICH** — International Council for Harmonisation; the body that issues harmonised pharmaceutical-development guidelines (ICH Q7, Q11, etc.).
- **IEDB** — Immune Epitope Database; a public database of T-cell and B-cell epitopes used for predicted-immunogenicity screening.
- **IMAC** — Immobilised Metal Affinity Chromatography; the primary purification step for His-tagged proteins (Ingram, 2025).
- **IND** — Investigational New Drug; the FDA submission required to begin human clinical trials of a drug or biologic.
- **INCI** — International Nomenclature of Cosmetic Ingredients; the standard ingredient-naming system required on cosmetic labels.
- **IPTG** — isopropyl β-D-1-thiogalactopyranoside; the small-molecule inducer of *lac*-operon-controlled expression systems in *E. coli*.
- **IRB** — Institutional Review Board; the human-subjects research ethics committee.

### J

- **JLABS** — Johnson & Johnson Innovation — JLABS; a network of private biotech incubators offering bench space, equipment, and mentorship.

### K

- **k<sub>L</sub>a** — volumetric oxygen-transfer coefficient; the engineering parameter that governs oxygen delivery in aerobic fermentation and is conserved during scale-up (§5.1).
- **KOL** — Key Opinion Leader; a senior clinician or scientist whose endorsement drives prescribing and dispensing behaviour.

### L

- **LAL** — Limulus Amebocyte Lysate; the standard endotoxin-quantitation assay for parenteral and topical biologics.
- **LCA** — Life-Cycle Assessment; the environmental-impact analysis required for sustainability claims (§14).
- **LBO** — leveraged buyout.

### M

- **MC1R** — melanocortin-1 receptor; the G-protein-coupled receptor on melanocytes that regulates eumelanin synthesis; loss-of-function variants correlate with melanoma risk.
- **MGH** — Massachusetts General Hospital; named as the institutional home of the Fisher Lab and the source of SIK-inhibitor IP.
- **MITF** — microphthalmia-associated transcription factor; the master regulator of melanocyte differentiation, downstream of MC1R.
- **MoCRA** — Modernization of Cosmetics Regulation Act of 2022 (US); the federal law that introduced facility registration, product listing, safety substantiation, and adverse-event reporting for cosmetics.
- **MoA** — Mechanism of Action.
- **MRA** — Melanoma Research Alliance; a US melanoma-research foundation, named as a partnership target.
- **MSRP** — Manufacturer's Suggested Retail Price.
- **MTEC** — Medical Technology Enterprise Consortium; a DoD-aligned funding consortium for medical-technology research.

### N

- **NADH** — nicotinamide adenine dinucleotide (reduced); a key intracellular electron donor and UV-A photosensitiser.
- **NCI** — National Cancer Institute (US); funder of the SPORE programme and other cancer-research grants.
- **NetMHCIIpan** — a widely used MHC-class-II epitope-prediction tool, used here for predicted-immunogenicity screening of CPP linkers.
- **NEXT** — nucleotide excision (repair) translation; a placeholder for the broader NER (nucleotide excision repair) pathway that UV-endonuclease initiates.
- **NIH** — National Institutes of Health (US); funder of NIH SBIR/STTR, the largest non-dilutive funding source in the plan.
- **NIAMS** — National Institute of Arthritis and Musculoskeletal and Skin Diseases (an NIH institute).
- **NNT** — nicotinamide nucleotide transhydrogenase; an inner-mitochondrial-membrane enzyme implicated in UV-DNA-damage protection (MGH 2021).
- **NSF** — National Science Foundation (US); funder of NSF SBIR/STTR.

### O

- **OEM** — original equipment manufacturer.
- **OGG1** — 8-oxoguanine DNA glycosylase 1; the base-excision-repair enzyme that removes oxidised guanine lesions; used by Neova (§6.2.1) and optional in the Shield cassette.
- **OPEX** — operating expenditure; recurring costs (distinguished from CAPEX).
- **OTA** — Other Transaction Authority; a DoD contracting vehicle that is faster and more flexible than a traditional grant or contract.
- **OTD** — Office of Technology Development; the institutional unit responsible for IP and licensing at Harvard/MGH and similar academic centres.
- **OTC** — over-the-counter; a regulated FDA product category that includes sunscreens (currently under monograph).
- **OUR** — oxygen uptake rate; an online process-monitoring signal in fermentation.

### P

- **PBC** — Public Benefit Corporation; a Delaware corporate form that legally commits the company to balance profit with a stated public benefit (§12).
- **PD** — process development.
- **PEO** — Professional Employer Organisation; a co-employment vehicle for hiring across jurisdictions.
- **PI** — Principal Investigator; the lead scientist on a grant or contract.
- **P/V** — specific power input per unit volume; the second engineering parameter conserved during fermentation scale-up.
- **PCC** — see ÄKTA PCC.
- **PMI** — Process Mass Intensity; the mass of all materials used per mass of product, a standard LCA metric.

### Q

- **QA** — Quality Assurance.
- **QC** — Quality Control.

### R

- **R9** — nonaarginine; a poly-arginine CPP, named as an alternative to TAT.
- **RFdiffusion** — a diffusion-based generative protein-design model from the Baker lab, used here for enzyme-scaffold design.
- **ROS** — reactive oxygen species; the family of oxygen-containing radicals and non-radicals (O<sub>2</sub><sup>•−</sup>, H<sub>2</sub>O<sub>2</sub>, <sup>1</sup>O<sub>2</sub>, •OH) that drive UV-induced cellular damage.
- **RFP** — Request for Proposal; a procurement vehicle, common in military and aerospace sales.

### S

- **SAB** — Scientific Advisory Board.
- **SAFE** — Simple Agreement for Future Equity; a Y Combinator-originated early-stage financing instrument.
- **SAM** — Serviceable Addressable Market.
- **SBIR** — Small Business Innovation Research; a US federal non-dilutive funding programme (NIH, DoD, NSF, NASA, and other agencies).
- **SEC** — size-exclusion chromatography (in the bioprocess context); also Securities and Exchange Commission (in the financial context).
- **SEER** — Surveillance, Epidemiology, and End Results; the NCI cancer-registry programme.
- **SID** — Society for Investigative Dermatology; the principal academic dermatology research society.
- **SIK** — salt-inducible kinase; a kinase family inhibited in topical small molecules under development at MGH for UV-independent skin pigmentation (§11.1).
- **SKU** — Stock-Keeping Unit; a single product variant.
- **SOD** — superoxide dismutase; the enzyme that converts O<sub>2</sub><sup>•−</sup> to H<sub>2</sub>O<sub>2</sub> and O<sub>2</sub>.
- **SOM** — Serviceable Obtainable Market.
- **SOP** — Standard Operating Procedure.
- **SPF** — Sun Protection Factor; the regulated label metric for sunscreen UV-B protection.
- **SPORE** — Specialised Programme of Research Excellence; an NCI-funded translational-cancer-research network.
- **SPTFF** — single-pass tangential flow filtration; a continuous-DSP unit operation for desalting and concentration.
- **STR** — Stirred-Tank Reactor; the standard fermentation vessel geometry.
- **STTR** — Small Business Technology Transfer; the NIH/DoD/NSF/NASA non-dilutive programme that requires a nonprofit-research partner (§8.1).
- **SOSV** — the venture firm that operates the IndieBio biotech accelerator.

### T

- **TAM** — Total Addressable Market.
- **TAT** — the trans-activator of transcription peptide from HIV-1 Tat; the prototype CPP and the lead fusion partner for T-SOD (Frankel & Pabo, 1988; Chen et al., 2016).
- **TFF** — tangential flow filtration; the standard DSP technique for concentration and buffer exchange.
- **T<sub>m</sub>** — thermal melting temperature; the temperature at which 50% of a protein is unfolded, used as a stability metric.
- **T-SOD** — TAT-fused human Cu/Zn-SOD; the lead Shield asset.

### U

- **USAMRDC** — US Army Medical Research and Development Command.
- **UF-DF** — ultrafiltration / diafiltration; a DSP step combining concentration and buffer exchange.
- **UV-A / UV-B / UV-C** — ultraviolet radiation sub-bands at 320–400 nm, 280–320 nm, and 100–280 nm respectively (§2.3).

### V

- **vvm** — vessel volumes per minute; the unit of gas-flow rate in fermentation.
- **VP** — Vice President.

### Y

- **yCCS** — yeast copper chaperone for superoxide dismutase; the co-expressed accessory protein that drives copper loading of recombinant Cu/Zn-SOD (Ahl et al., 2004; Ingram, 2025).

### Z

- **ZnO / TiO<sub>2</sub>** — zinc oxide / titanium dioxide; the two FDA-monograph-listed mineral UV filters, used in the optional UV-filter add-on to Shield Pro.

---

*End of Report.*
