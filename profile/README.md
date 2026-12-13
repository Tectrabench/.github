<p align="center">
  <a href="https://tectrabench.com">
    <img src="https://raw.githubusercontent.com/Tectrabench/.github/main/profile/assets/tectrabench-hero-banner.svg" alt="Tectrabench — Pure-Rust + wgpu 3D Geoscience &amp; Mine Engineering Desktop Suite" width="100%" />
  </a>
</p>

<p align="center">
  <strong>Native, Air-Gapped 3D Geological Modeling, Geostatistics, Remote Sensing, BLM Cadastral Staking &amp; Mine Engineering</strong><br />
  <a href="https://tectrabench.com"><strong>tectrabench.com</strong></a> &nbsp;&bull;&nbsp;
  <a href="https://tectrabench.com/#architecture">10-Domain Suite</a> &nbsp;&bull;&nbsp;
  <a href="https://tectrabench.com/#formats">Open Formats</a> &nbsp;&bull;&nbsp;
  <a href="https://tectrabench.com/#benchmarks">Numerical Parity</a> &nbsp;&bull;&nbsp;
  <a href="https://tectrabench.com/#licensing">4-Tier Offline Licensing</a> &nbsp;&bull;&nbsp;
  <a href="https://tectrabench.com/#roadmap">v3.0 &rarr; v3.5 Roadmap</a> &nbsp;&bull;&nbsp;
  <a href="mailto:hello@tectrabench.com">hello@tectrabench.com</a>
</p>

---

## Why Tectrabench Exists

Modern exploration, resource estimation, and mine engineering teams are forced to shuttle project data across **6 to 9 disconnected legacy packages**—exporting brittle CSVs, Shapefiles, DXFs, and intermediate block tables every time a new drillhole assay, blasthole cut, or water-level reading arrives.

**Tectrabench** (`com.tectrabench.app`) replaces fragmented multi-vendor handoffs with a **single memory-safe native binary** built from first principles in **100% Pure Rust** and hardware-accelerated via **`wgpu` (`DirectX 12` · `Metal` · `Vulkan`)**:

- **Zero External Runtime Sidecars:** `0` Python runtime environments, `0` external C/C++ GIS dynamic library conflicts, and `0` `.NET` or cloud-browser wrappers.
- **100% Air-Gapped Data Sovereignty:** Executes entirely on user-controlled hardware with **0 bytes of outbound telemetry**—engineered for remote exploration camps, core shacks, and firewall-restricted corporate mine networks.
- **Deterministic GPU-vs-CPU Numerical Parity:** Hardware GPU compute pipelines (with automatic multi-core CPU fallback) verified to **`<= 1e-4`** numerical parity against double-precision CPU reference solvers.
- **Unified `.tbench` Spatial Graph:** High-speed native project archives restoring full 3D geological, block-model, pit, underground, hydrogeology, and LOM workspaces into 60+ FPS 3D rendering in **`< 1.5 seconds`**, backed by automatic rolling crash recovery.
- **100% Permissive Dependency Tree:** Zero `GPL`, `LGPL`, or `AGPL` dependencies across the entire native codebase; published by **Bear Peak Holdings LLC** (`com.tectrabench.app`).

---

## Engine `v3.0` Platform Capabilities (10 Unified Domains — Built & Verified)

All ten core technical domains below are implemented natively in compiled Rust inside the `v3.0` desktop workbench.

<details open>
<summary><strong>01 // Pure-Rust GIS, Geodesy, Bare-Earth LiDAR &amp; Survey COGO</strong></summary>
<br />

- **Universal Global CRS &amp; Vertical Geodesy:** Dynamic project CRS authority across all 120 global UTM zones, Continental Albers, US State Plane (`m` &amp; `US Survey Foot`), Web Mercator, `.prj` WKT2, horizontal datum grids, orthometric geoid elevations, combined scale factor, and meridian convergence.
- **Native-Resolution Terrain &amp; `.las`/`.laz` LiDAR:** Preserves `100%` of native raster pixels (`0` downscaling, `0` cropping); multi-threaded ASPRS `.las`/`.laz` point-cloud ingestion with GPU bare-earth terrain filtering (`DTM`/`DSM`/`CHM`), multi-azimuth hillshade, slope/aspect/curvature, viewshed, smooth elevation contours, and gap-free watershed &amp; alluvial nickpoint hydrology.
- **High-Volume Vector Engine &amp; Detached Attribute Table:** High-speed vector streaming for `200,000+`-vertex layers, sub-millisecond spatial picking, `1.3M+`-row paging and formula calculation in a multi-monitor Detached Attribute Window, topological 2D/3D vector digitizing (50-step Undo/Redo), full spatial geoprocessing (`Buffer`, `Clip`, `Erase`, `Intersect`, `Union`, `Dissolve`, `Spatial Join`), scanned-map georeferencing, 4-mode geodesic &amp; 3D true-thickness calipers, survey `COGO` traverse closure &amp; metes-and-bounds generation, offline tile basemaps, and scaled `ANSI A–E` / `ISO A4–A0` engineering plan sheets &amp; multi-sheet OGC `GeoPDF` map atlases.
</details>

<details open>
<summary><strong>02 // BLM Cadastral Claim Staking (43 CFR &sect; 3832 / &sect; 3833) &amp; Surface Disturbance (&sect; 3809)</strong></summary>
<br />

- **Federal Lode, Placer, Mill &amp; Tunnel Staking:** Survey-grade BLM Lode grids, PLSS Aliquot &amp; Government-Lot Placer subdivision (`10`–`160 ac` individual &amp; association placers), `5.0-acre` Mill Sites (`§ 3832.30`), and `3,000-ft` Tunnel Sites (`§ 3832.40`) with optional Western-State statutory profiles.
- **Cadastral Restoration &amp; Senior Conflict Clipping:** Public-land section-corner restoration, historic Mineral Survey (`MS`) patent alignment, senior claim/patent/withdrawal net-acreage clipping (`GROSS_AC` vs. `NET_OPEN_AC`), automatic open-ground discovery monument placement, off-tract Witness Corners (`WC`), PLSS section-corner tie-lines, and flush claim-block boundary docking.
- **Statutory County &amp; BLM Filing Packages:** Locked **`1" = 500'` Legal (`8.5"×14"`) &amp; Tabloid (`11"×17"`)** vector `.pdf` claim plats (with dedicated County Recorder stamp block), editable `.docx` Notices/Certificates of Location, annual maintenance / FLPMA / Small Miner Waiver filings, CAD `.dxf`, GPS stakeout `.csv`, and live **`43 CFR § 3809` `5.0-acre` NOI vs. Plan-of-Operations** disturbance rollups across roads, drill pads, pits, dumps, and portals.
</details>

<details open>
<summary><strong>03 // Exploration Geochemistry, Compositional Analysis &amp; Industrial Stoichiometry</strong></summary>
<br />

- **Assay Preprocessing &amp; Stoichiometry:** Detection-limit (`<DL`/`>UL`) handling, closed compositional log-ratio transforms, custom formula evaluation, and automated industrial mineral stoichiometry (high-purity carbonate, dolomite, Portland cement raw-mix moduli, silica purity, deleterious oxide totals, and specification pass/fail gates).
- **Interactive Multivariate &amp; Classification Workbench:** Formation-stratified &amp; claim-tagged robust summary statistics; 60 FPS 2D/3D brush-linked geochemical classification diagrams (alteration plots, carbonate &amp; silicate ternaries, immobile trace ratios, rare-earth spider diagrams, multivariate PCA biplots, cluster dendrograms, and pathfinder halo views).
- **Field &amp; Drainage Analytics:** Upstream catchment dilution unmixing for stream-sediment surveys, matrix-stratified field `pXRF`-to-laboratory calibration, and GPU structurally anisotropic 2.5D anomaly heatmaps &amp; vector iso-contours.
</details>

<details open>
<summary><strong>04 // Drillhole Database, Commercial Lab QA/QC, Core Photogrammetry &amp; 7-Track Strip Logs</strong></summary>
<br />

- **Relational Drillhole &amp; Multi-Survey Engine:** `Collar`, `Survey`, `Lithology`, `Assay`, and `Structure` validation with strict and auto-heal topology checks, multi-instrument downhole survey priority (`Gyro > Multi-Shot > Single-Shot`), geomagnetic declination &amp; grid-convergence correction, magnetic disturbance screening, and spherical-arc minimum-curvature 3D desurveying.
- **Commercial Lab Merger &amp; Statistical QA/QC:** Native commercial assay laboratory certificate parsers with blind sample dispatch tracking, automated overlimit method precedence, assay unit normalization, whole-rock oxide+LOI closure checks, CRM control charts, blank carryover diagnostics, stage-stratified (`Field`/`Coarse`/`Pulp`) duplicate precision analysis, external umpire lab comparisons, top-cut capping analysis, and economic ore-envelope compositing.
- **Core Tray Photogrammetry, Borehole Televiewer &amp; Publication Plates:** Perspective core-tray photo de-warping, driller depth-marker registration with core-loss tracking, wet/dry 3D downhole core texture cylinders, core-tray hyperspectral mineral logging, `ATV/OTV` borehole televiewer structural picking, digital `RQD`, oriented-core `(&alpha;, &beta;)` to true 3D Strike/Dip conversion, 3D multi-threshold grade &amp; purity iso-shells, scaled **7-Track Downhole Graphic Strip Logs** (`.pdf`/`.svg`), and **Multi-Page Serial Cross-Section Books** (`.pdf`/`.dxf`).
</details>

<details open>
<summary><strong>05 // Zero-Downscaling Hyperspectral Remote Sensing, 2D/3D Geophysics &amp; Explainable ML</strong></summary>
<br />

- **Full-Resolution Multispectral &amp; Hyperspectral Cubes:** `100%` native-pixel ingestion (`GeoTIFF`, `ENVI BIL/BSQ/BIP`, `NetCDF-4/HDF5`) for **AVIRIS-NG/3, NASA EMIT, DLR EnMAP, ASTER, Sentinel-2 &amp; Landsat 8/9** across metallic and industrial mineral deposit systems.
- **Imaging Spectroscopy &amp; Radiometrics:** VSWIR + TIR mineral identification, sub-nanometer absorption wavelength-shift mapping, instant full-cube pixel spectrum inspection, terrain illumination correction, fractional mineral abundance unmixing, and airborne Gamma-Ray Radiometrics (`K%`, `eTh`, `eU` &amp; ternary composites).
- **Potential-Field, Electrical, Electromagnetic &amp; Seismic Geophysics:** 2D wavenumber potential-field filtering, flight-line decorrugation, depth-to-source estimation, terrain-corrected Bouguer &amp; isostatic gravity, `2D ERT/IP` &amp; `SEG-Y` reflection seismic 3D curtains, **Geologically Constrained 3D Magnetic, Gravity &amp; Joint Inversions**, **2.5D/3D Terrain-Aware DC/IP Inversions**, and **Airborne AEM Conductivity &amp; 3D Plate Modeling**.
- **Explainable Target Fusion:** Multi-layer spatial machine-learning prospectivity modeling with per-target feature attribution, concentration-area diagnostics, and evidence-weighted prospect ranking.
</details>

<details open>
<summary><strong>06 // 3D Implicit Structural, Stratigraphic, Vein &amp; Lithofacies Geomodeling</strong></summary>
<br />

- **Unified Surface-to-Subsurface Implicit Engine:** Builds watertight 3D geological models from surface contact maps, terrain attitudes, structural stations, and drillhole intercepts across Map-Only, Drillhole-Only, and Hybrid workflows.
- **Fault Networks, Folded Terranes &amp; Pinch-Out Veins:** 3D curvi-planar fault networks with fault-fault truncation relationships and fault-block displacement restoration; overturned and recumbent fold modeling with interactive cross-section steering; chronological stratigraphic piles supporting conformable sequences, erosional unconformities, valley veneers, 3D intrusions, branching vein networks, and pinching-out shear/epithermal veins.
- **Stochastic Facies &amp; Structural Uncertainty:** Automated spatial-geochemical domaining, 3D lithofacies simulation, DEM-clipped manifold solids, 3D structural uncertainty volumes, Leave-One-Hole-Out (`LOHO`) cross-validation, and analytical volume/tonnage verification.
</details>

<details open>
<summary><strong>07 // Unified 3D Sub-Blocked Resource Modeling &amp; JORC / NI 43-101 / SEC S-K 1300 Reporting</strong></summary>
<br />

- **Adaptive Boundary Sub-Blocking &amp; Unfolding:** Multi-million-cell parent and boundary sub-blocked 3D models honoring topography, stratigraphic contacts, veins, and fault planes at 60+ FPS; 3D stratigraphic unfolding and contact-dilution profiling.
- **Variography, Neighborhood Optimization &amp; Declustering:** Downhole nugget analysis, `360°` 3-plane directional variogram fans, nested 3D anisotropy fitting, interactive Kriging Neighborhood Analysis (`KNA`), and 3D spatial declustering.
- **GPU Estimation, Multivariate Co-Kriging &amp; Conditional Simulation:** Locally varying anisotropy; multi-pass 8-octant GPU/CPU **Ordinary Kriging (`OK`), Indicator Kriging (`IK`), Multiple Indicator Kriging (`MIK`), `IDW` &amp; `NN`** with block-support discretization, Kriging Efficiency &amp; Slope of Regression; closed **Multivariate Oxide Co-Kriging**; **Selective Mining Unit (`SMU`) Change-of-Support Conditioning**; and **3D Conditional Simulation (`P10/P50/P90` grade uncertainty)**.
- **Resource Economics &amp; Statutory Reporting:** Multi-commodity metallic &amp; tiered industrial mineral NSR, Measured/Indicated/Inferred classification, global mean-bias checks, Grade-Tonnage curves, and multi-axis Swath validation plots.
</details>

<details open>
<summary><strong>08 // Surface Mine Engineering, Geotech, Haulage, TSF &amp; 3D Transient Hydrogeology</strong></summary>
<br />

- **Haul Roads, Corridors &amp; Drill Fans:** Automated terrain-aware Excavator (zero-fill hillside cut) and Bulldozer haul road design with vertical curves, stopping sight distance, superelevation, MSHA `30 CFR § 56.9300` safety berms, drainage culverts, and mass-haul balancing; 3D drill-pad bench earthworks, GPU 3D fan targeting, borehole deviation &amp; anti-collision scanning, and turnkey contractor RFQ packages.
- **Slope Stability, Exact Pit Optimization, Fleet Sim &amp; Tailings/Leach Facilities:** Lower-hemisphere stereonets, **3D Bench Wedge Risk (`PoF%`)**, and 2D rock-mass **Limit-Equilibrium Slope Stability**; multi-process block economics, **Exact Pseudoflow Nested Pit Shells**, practical minimum-mining-width pushbacks, multi-exit spiral ramps, collar slot-cuts, swell-balanced waste dumps, and watertight terrain daylight stitching; 3D rimpull/retarder/`TKPH`/diesel-trolley-BEV fleet cycle simulation; and native-terrain **Tailings Storage (`TSF`), Dry-Stack &amp; Heap-Leach Facility** design.
- **3D Hydrogeology &amp; Mine Dewatering:** Fault-compartmentalized 3D water-table modeling, open-pit &amp; underground groundwater inflow forecasting, **GPU/CPU 3D Transient Groundwater Simulation**, optimized dewatering wellfield &amp; horizontal toe-drain design (coupled directly into pit-wall pore-pressure stability), aquifer &amp; packer test curve-matching, total-dynamic-head (`TDH`) pump sizing, site water balance, and stochastic post-closure pit-lake rebound (`43 CFR § 3809.420`).
</details>

<details open>
<summary><strong>09 // 3D Underground Stope Optimization, Ventilation, Geomechanics, Blasting, Backfill &amp; Caving</strong></summary>
<br />

- **Structurally Aligned Stope Optimization &amp; Access:** Longitudinal and Transverse 3D **Mineable Stope Optimizer (`LHOS`, `Cut & Fill`, `Drift & Fill`, `Room & Pillar`)** with overbreak dilution (`ELOS`) and Crown/Rib/Sill pillar design; valley &amp; in-pit portals, 3D footwall spiral declines, LHD/truck haulage &amp; passing-bay simulation, and **Decline-vs.-Shaft Skip-Hoisting Trade-Off** &amp; infrastructure CAD.
- **3D Ventilation &amp; Underground Geomechanics:** **3D Ventilation Network** airflow, diesel/BEV heat &amp; psychrometric solver with fan duty sizing and `CO`/`NOx` blast re-entry timers; **Underground Rock-Mass Stability Graphs**, cable-bolt support, 3D roof/wall wedge analysis, and crown/sill pillar arching mechanics.
- **Ring Drill-Blast, Paste Backfill, Mass Caving &amp; Cavity Reconciliation:** Radial underground ring blast fan design (wet-hole explosive switching, vibration damage envelopes, electronic timing &amp; `IREDES` rig export); **Cemented Paste (`CPB`) &amp; Rockfill (`CRF`)** strength &amp; pipeline hydraulics; **Sublevel &amp; Block/Panel Caving** layouts, draw-column mixing &amp; fault-aware surface subsidence modeling; and **`CMS` Cavity LiDAR 3D Overbreak/Underbreak Reconciliation**.
</details>

<details open>
<summary><strong>10 // Short-Term Grade Control, Feed Blending, Hybrid LOM Scheduling, Stochastic DCF &amp; 3D Data Rooms</strong></summary>
<br />

- **Bench Drill-Blast, Swelled Muckpile &amp; Multi-Flitch Dig-Lines:** Hillside blast-shot panelization, staggered &amp; presplit blast patterns, wet-hole explosive switching, fragmentation &amp; vibration/flyrock safety envelopes, `MWD` rock-hardness logging, dense SMU blasthole kriging, **mass-conserving 3D blast-movement &amp; swelled muckpile modeling** (`$` ore-loss/dilution audit), multi-flitch selective dig-lines, and GPS machine-guidance exports (`.dxf`, `.shp`, `LandXML 1.2`, `IREDES .xml`).
- **Kiln, Mill &amp; Smelter Feed Optimization + `M1 -> M4` Reconciliation:** Mathematical feed blending across chemical grades, industrial carbonate/cement/clinker moduli, and metallic smelter penalty schedules; stockpile homogenization modeling, discrete wet-payload haul-truck dispatch recipes, and **`M1 -> M2 -> M3 -> M4` (`F1 / Truck Factor / F2 / F3` + `CUSUM`)** mine-to-plant reconciliation.
- **Hybrid OP+UG Life-of-Mine Scheduling, Stochastic DCF &amp; 4D Playback:** Automated Open-Pit-to-Underground transition depth analysis, dynamic cut-off &amp; multi-destination stockpile MILP scheduling, multi-stage mill-expansion &amp; satellite-hub optimization, concentrate/doré smelter &amp; industrial FOB realization with tax/royalty schedules, **GPU-Accelerated Stochastic DCF &amp; Real-Options Valuation (`P10/P50/P90`, `VaR`, `DSCR`)**, interactive **4D Space-Time Viewport Scrubber**, and 4K `.mp4`/`.webm` animation export.
- **Bilateral 3D CAD, `.tbench` Archives &amp; Encrypted Zero-Install 3D Data Rooms:** Bilateral **`OMF v1.0 & v2.0`**, Apache Parquet, 3D Boolean CSG (`Union`/`Intersect`/`Difference`/`Split`), end-of-month survey cut/fill volumetrics, `1/2/4-Quad` CAD viewports, 3D magnetic snapping &amp; structural plane calipers, multi-monitor Pop-Out tool windows, native **`.tbench`** archives, and a **WYSIWYG 2D/3D Web-Map Studio exporting Single-File `AES-256-GCM` Zero-Install WebGL2 Corporate JV Data Rooms** (with tamper-evident NDA watermarks &amp; Pre-NDA grade/location redaction).
</details>

---

## Open Interoperability Matrix (`Zero Vendor Lock-In`)

| Domain | Supported Native Import &amp; Export Formats |
| :--- | :--- |
| **Project &amp; Open Mining Exchange** | `.tbench` (Linked &amp; Portable Self-Contained Archives), **Open Mining Format (`OMF v1.0 & v2.0` `.omf`)**, **Apache Parquet (`.parquet`)**, Sub-Blocked `.csv`, GeoEAS `.out` |
| **3D CAD, Solids &amp; Machine Control** | CAD Exchange `DXF` (`3DFACE` / `POLYFACE` / `MESH` / 3D `POLYLINE`), Wavefront `.obj + .mtl`, Binary glTF 2.0 (`.glb`), **LandXML 1.2 (`.xml`)**, `.stl`, `.ply`, `.t3`, `.str/.dtm`, `TSurf (.ts)`, **`IREDES` Smart-Drill `.xml`** |
| **Vector GIS, Cadastral &amp; Offline Tiles** | Shapefile (`.shp/.shx/.dbf/.prj`), OGC GeoPackage (`.gpkg`), File Geodatabase (`.gdb/.gdb.zip`), FlatGeobuf (`.fgb`), `.geojson`, `.kml/.kmz`, **`PMTiles`**, `.mbtiles` |
| **DEM, LiDAR &amp; Imaging Spectroscopy** | GeoTIFF (`.tif/.tfw`), ASPRS LiDAR (`.las/.laz`), **ENVI Hyperspectral Cubes (`.bil/.bsq/.bip + .hdr`)**, **NetCDF-4 / HDF5 (`.nc/.h5`)** |
| **Geophysics &amp; Borehole Logs** | ASCII &amp; Binary Geophysical Grids (`.grd` / `.ers`), `2D ERT/IP (.dat/.stg)`, **Reflection Seismic (`SEG-Y` Rev 0/1/2)**, Commercial Laboratory Assay Certificates (`.csv`), Core Photos (`.png/.jpg/.webp/.tif`) |
| **Statutory, Boardroom &amp; Media Deliverables** | `1"=500'` Statutory BLM/County Vector `.pdf` &amp; `.docx`, **OGC `GeoPDF` Map Atlases**, Scaled 7-Track Strip Logs &amp; Serial Section Books (`.pdf/.svg/.dxf`), Encrypted Zero-Install WebGL2 Data Rooms (`.html`), 300-DPI `.png`, 4K `.mp4/.webm` |

---

## First-Principles Numerical &amp; GPU Parity Verification

Competent Persons, Qualified Persons, and Professional Engineers cannot sign off on black-box heuristics. Core computational kernels in Tectrabench are verified against analytical solutions, published operations-research benchmarks, and strict GPU-vs-CPU parity tolerances:

| Computational Domain | Reference Standard / Benchmark | Verified Tolerance |
| :--- | :--- | :--- |
| **3D Drillhole Desurveying &amp; Analytical Solids** | 36-hole closed-form 3D analytical carbonate/pinching-vein phantom benchmark &amp; public USGS 3DEP / NBMG mapping suites | **`<= 1e-6 m`** trajectory delta &amp; `100.0000%` oxide closure |
| **Ultimate Pit Closure &amp; Daylight Earthworks** | Multi-sector kinematic precedence, nested revenue-factor pushbacks, active claim barriers &amp; terrain daylight stitching | **`0`** undermined precedence arcs &amp; **`<= 1.5%`** daylight volume delta |
| **Hardware `wgpu` vs. `f64` CPU Compute** | 60+ release parity suites across 3D geology, variography, 3D kriging, conditional simulation, hyperspectral unmixing, transient groundwater &amp; stochastic DCF | **`max_abs_diff <= 1e-4`** |
| **3D Blast-Movement Muckpile &amp; `OMF` I/O** | 3D swelled muckpile mass/metal conservation &amp; bilateral `OMF v1/v2` workspace round-trips | **`< 1e-9`** relative conservation |
| **Project Archive &amp; Data-Room Integrity** | `.tbench` source-file integrity hashing, atomic crash-recovery ring &amp; W3C WebCrypto `AES-256-GCM` tamper rejection | **`SHA-256`** verified archives &amp; authenticated 3D `.html` |

---

## Single-Binary 4-Tier Offline Licensing (`Ed25519 .tblic`)

One signed native binary serves every user tier—from frictionless `$0` 3D workspace inspection and university classrooms to full air-gapped mine operations—with **zero USB dongles and zero cloud license check-ins**:

| Edition | Access Model | Unlocked Scope |
| :--- | :--- | :--- |
| **1. `Free Scout` (3D Viewer)** | **`$0` Forever** *(Unlicensed Default)* | Open &amp; orbit any `.tbench` workspace at 60+ FPS, full 2D/3D GIS viewing &amp; vector digitizing, measurement suite, downhole interval inspection, claim-grid previews &amp; coarse 3D model previews (commercial exports locked). |
| **2. `Academic Edition`** | **`$0` for Verified `.edu`** | Full high-resolution 3D implicit, sub-blocked resource, open-pit, underground, hydrogeology &amp; LOM engines unlocked for university teaching &amp; thesis research (non-commercial academic attribution stamped on exports). |
| **3. `Pro Explorer & Permitting`** | **Offline `.tblic` Key** | Full GIS/LiDAR, BLM `43 CFR § 3832/3833` claim staking &amp; `1"=500'` statutory filing packages, surface geochemistry, commercial lab QA/QC, core logger, hyperspectral &amp; geophysical target fusion, drill fans, excavator haul roads &amp; `Tectrabench Field` mobile companion. |
| **4. `Enterprise Operations`** | **Offline `.tblic` Key** | Full high-resolution 3D implicit &amp; sub-blocked estimation/simulation, open-pit/geotech/TSF, 3D underground stope/ventilation/backfill/caving, 3D transient dewatering, short-term drill-blast/dig-lines/feed blending, hybrid MILP LOM + Stochastic DCF, and encrypted Corporate JV 3D HTML Data Rooms. |

---

## Product Roadmap (`v3.0` Built &rarr; `v3.5` Cross-OS &amp; Mobile Release)

| Release | Status | Milestone Scope |
| :--- | :--- | :--- |
| **`v3.0` Desktop Engine** | **Built &amp; Verified** | Complete 10-domain Pure-Rust + `wgpu` Desktop Suite, native `.tbench` project archives &amp; crash recovery, and encrypted zero-install WebGL2 Corporate JV 3D Data Rooms. |
| **`v3.1` Offline Field Packs** | **Next Active Milestone** | **Offline Field Pack &amp; GPS Stakeout Companion** — Pure-Rust OGC `.gpkg`, `.gpx`, `.tbfield` &amp; WGS84 ellipsoidal bullseye stakeout bundles with 1-click desktop sync. |
| **`v3.2` Tectrabench Field** | **Planned** | **Native `iOS` &amp; `Android` Field Edition** — High-contrast daylight touch UI, Bluetooth RTK/GNSS bullseye stakeout, geotagged monument camera check-off, digital compass-clinometer `Strike/Dip`, QR sample logger &amp; offline `.tbench` pocket viewer. |
| **`v3.3` Offline `.tblic` Keys** | **Planned** | **Cross-Platform `Ed25519` Cryptographic Licensing** — Air-gapped drag-and-drop `.tblic` activation across desktop and mobile with offline camp lease support. |
| **`v3.4` Local Copilot &amp; Tours** | **Planned** | **`< 15 ms` Offline `Ctrl+K / Cmd+K` Navigator &amp; Spotlight Coach** — Local natural-language workflow router, supervised parameter pre-fill, and interactive UI Spotlight Tours. |
| **`v3.5` 5-OS Commercial Launch** | **Planned (Q1 2027)** | **Full `Windows` · `macOS` · `Linux` Desktop Parity &amp; Signed Installers** — Offline camp installers, iOS/Android field companions &amp; live partner showcase at **SME MINEXCHANGE 2027 (Denver, CO · Feb 28 – Mar 3, 2027)**. |

---

## Q1 2027 Design Partner Pilots &amp; Enterprise Data Trials

We are onboarding a focused cohort of exploration groups, industrial mineral &amp; aggregate quarry operators, resource consultancies, and major-miner orebody knowledge teams ahead of **SME MINEXCHANGE 2027 in Denver, Colorado (Feb 28 – Mar 3, 2027)**:

- **Track A — 90-Day Design Partner Pilot** *(Exploration Contractors, Consultancies &amp; Quarries)*
- **Track B — Scoped 4-Month Enterprise Data Trial** *(Major Producers, Orebody R&amp;D &amp; University `.edu` Labs)*

**Website:** [https://tectrabench.com](https://tectrabench.com) &nbsp;&bull;&nbsp; **Inquiries &amp; Pilot Applications:** [hello@tectrabench.com](mailto:hello@tectrabench.com)

---

<sub><strong>Bear Peak Holdings LLC d/b/a Tectrabench</strong> &bull; Registered Office: 19094 E Oberlin Dr, Aurora, CO 80013, USA.<br />
<strong>Data Sovereignty &amp; Regulatory Notice:</strong> Tectrabench executes 100% locally on user-controlled hardware and transmits zero customer project data or background telemetry. All geological models, cadastral claim plats, resource estimates, geotechnical analyses, pit/underground optimizations, and financial schedules require independent verification and sign-off by an appropriately licensed or qualified professional (PLS / PE / Competent Person / Qualified Person) prior to statutory filing or public technical disclosure under BLM 43 CFR, JORC, NI 43-101, or SEC Regulation S-K 1300. &copy; 2026&ndash;2027 Bear Peak Holdings LLC. All rights reserved.</sub>
