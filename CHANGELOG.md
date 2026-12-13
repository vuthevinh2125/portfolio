# Changelog

A log of each round of changes to this portfolio, newest first. Each entry says what changed, why, and how it was checked.

## 2026-12-13 · labelqc: label noise with known answers

- labelqc card, "Finding label errors with a model": adds the known-answer result (labelqc repo `experiments/results_noise/log.jsonl`): medical-pills labels with 20% of boxes deleted on purpose; 826 missing-label flags, 780 correct (94.4%), 780 of 935 deleted boxes found (83.4%). Shown rounded as 94% and 83%.
- Dashboard page `labelqc/` rebuilt from the repo's `docs/` with the new section.

## 2026-12-13 · labelqc: tracking flags vs ground truth

- labelqc card, Layer 2: the video numbers are replaced by a measurement against human ground truth (labelqc repo `experiments/results_tracking_gt/`): TUD-Campus + TUD-Stadtmitte (py-motmetrics sample data), one tracker's output; with the mid-image start/end check, 17 of 23 flags (74%) are within 3 frames of a real error on the same track, and 17 of 35 id switches / hops / breaks are flagged. Limits line updated to match; tests 13 → 15.
- Dashboard page `labelqc/` rebuilt from the repo's `docs/`.

## 2026-12-13 · labelqc: polygons and results dashboard

- New page `labelqc/` (https://vuthevinh2125.github.io/portfolio/labelqc/): the labelqc results dashboard, copied from the labelqc repo's `docs/` (built by `experiments/build_dashboard.py`, every number read from the experiment outputs). The labelqc card links to it with a "Results dashboard" button.
- labelqc card mentions segmentation polygons; tests 12 → 13. Polygon results (labelqc repo `experiments/results_polygons/`): 929 COCO128-seg polygons, 82 in several pieces; flags 60 → 19 after splitting at bridges; 19 reviewed by eye: 3 real outline errors, 10 real thin parts or tiny objects, 6 unclear.
- Skills: Data & cloud adds segmentation polygons to label QC.
- To update the dashboard: rebuild in the labelqc repo, then copy `docs/` here into `labelqc/`.

## 2026-12-13 · labelqc: finding label errors

- labelqc card: new feature "Finding label errors with a model"; the two-annotator pack moved into "Limits stated" (prepared, not done); tests 11 → 12. Numbers from the labelqc repo (`experiments/results_suspects/`): top 24 flags reviewed by eye per dataset, COCO128 (YOLO11m) 8 label / 4 model / 12 unclear, medical-pills (YOLO11n, 2-fold cross-validation) 1 / 19 / 4. Reviews were done by Claude and are listed per flag in the repo for re-checking.
- Skills: ML & evaluation adds finding label errors from cross-validated model predictions.

## 2026-12-13 · labelqc: tracking, 3D cuboids, active learning

- labelqc card rewritten around three layers (2D boxes, video tracks, 3D LiDAR cuboids) plus features. All numbers come from the labelqc repo's `experiments/` results: tracking on OpenCV's vtest.avi auto-tracked by YOLO11n + ByteTrack (795 frames, 35 tracks, 44 flags on 22 tracks; two flags checked by eye, both occlusion); KITTI (3 real frames, 6 objects, no flags on human labels, 3/3 injected errors caught); active learning on medical-pills (2 seeds; 48 uncertainty-picked images beat 80 random on mAP50-95 in both: 0.673 vs 0.629, 0.705 vs 0.658); 11 tests on GitHub Actions (Python 3.10, 3.12, 3.13, passing).
- Limits stated on the card: optimistic pre-label numbers, no ground truth for the video, tiny KITTI sample, two-annotator study not done yet.
- Skills: ML & evaluation adds active learning and YOLO fine-tuning; Data & cloud adds MOT and KITTI formats and 2D/track/3D label QC.

## 2026-12-12 · labelqc project card with real results

- New project card **labelqc** after NetSentinel. Numbers come from the COCO128 experiment in the labelqc repo (`experiments/results/`): 929 human labels checked (4 boxes under 4 px, 2 unlabeled images, 9 of 80 classes empty); YOLO11n pre-labels vs human labels peak at F1 0.61 (conf 0.25); at conf 0.5, precision 0.93 and recall 0.38; recall 20% on small vs 81% on large objects; 18 matched boxes with the wrong class. The card states that YOLO11n was trained on these images, so the numbers are optimistic.
- Skills: Machine learning & evaluation adds evaluating model pre-labels against human labels.
- Inter-annotator agreement between two people has not been measured yet, so the card does not claim it.

## 2026-12-12 · Skills from labelqc

- Skills: Machine learning & evaluation adds inter-annotator and gold-set agreement for labels (IoU box matching, F1); Data & cloud adds the COCO annotation format and automated label quality checks.
- Source: [labelqc](https://github.com/vuthevinh2125/labelqc), a Python tool for COCO bounding-box label QC. At that point it had only been run on synthetic demo data.

## 2026-11-22 · VietUrban: five languages and the latest repository state

- VietUrban card: 436 commits; "Story opening, five languages" (runtime localisation into English, Vietnamese, Chinese, Japanese and Korean, subtitles included, UI fits each language); "Two game modes" notes that Nam's mode adds accounts and cloud saves on Firebase; stack adds localisation.
- Skills: runtime localisation (5 languages, CJK fonts).
- The game's own README on GitHub was brought up to date the same day.

## 2026-11-18 · VietUrban card brought up to date

Checked against the repository (400 commits, 340 by Vinh; README; code under Assets/Project):
- Two-person project led by Vinh; Hanoi-style district rebuilt in code with motorbike traffic and real riders, electric vehicles, street vendors.
- Economy layer now describes the Restock Advisor (forecast learned from sales history, newsvendor rule for fresh food, tested against a 7-day average on 3 simulated scenarios).
- Features: delivery robbery and staged-accident scam; optional night horror events with a Settings switch and content warning; Nam's food-delivery game merged as a second mode.
- Numbers: 75+ automated tests (41 test functions; pass status not claimed, Unity was not run here), 41,000+ lines of C# in supermarket mode, 28 Editor tools.
- Removed figures that the city rebuild may have changed (14 vehicles, 22 pedestrians, 73 addresses).
- Skills: runtime NavMesh carving, procedural meshes and sound, Mixamo animation, demand forecasting.

## 2026-11-18 · NetSentinel: RAG and LLM triage

- NetSentinel card: layer 3 now describes the RAG knowledge base and OpenAI-compatible models; two features replaced with measured results ("A knowledge base, measured": 1,602 ATT&CK and Sigma documents, right technique family in the top 5 for 67% of real alerts; "LLM triage of real alerts": first Gemini 3.1 Flash-Lite run on 60 cases). Stack adds RAG, BM25, Gemini API and Sigma.
- Skills: AI engineering adds RAG with citations and OpenAI-compatible APIs; security adds Sigma rules; ML & evaluation adds retrieval recall@k and grading LLMs against hidden labels.
- The with/without-RAG triage comparison is not on the page yet: it has not been run.

## 2026-11-10 · Skills from NetSentinel

- New skill cards: **Security & detection** (Zeek / NetFlow / DNS intrusion detection, C2 beaconing, MITRE ATT&CK, alert correlation, false-positive triage, real malware traffic) and **Machine learning & evaluation** (Isolation Forest, robust z-scores, ground-truth evaluation, blind tests, Monte Carlo).
- Data & cloud gains NumPy and Flask; Infrastructure & DevOps gains GitHub Actions CI and pytest. Eight cards now fill a 4 × 2 grid.

## 2026-11-10 · Experience & education first

- Moved "Experience & education" (VTV, University of Greenwich) to right after the hero, before About and Projects, so recruiters see it first.
- Renumbered the section hops (experience 01, about 02, projects 03), reordered the nav, the auto demo tour and the build animation to match.
- Checked on desktop and phone width: no sideways scroll, no console errors.

## 2026-11-10 · NetSentinel blind test

- NetSentinel card: added the blind test on IoT-23 (detectors frozen, run once: 16/20 infected IoT devices caught); the result tile now shows 16/20.

## 2026-11-10 · NetSentinel on real traffic

- NetSentinel card: one feature now reports the evaluation on 28 real, labelled malware captures (14/18 infected host-days caught, 2.2 false alerts a day, the IPv6 bug real data exposed), and one result tile shows 14/18. Added Zeek to the stack.

## 2026-11-10 · NetSentinel project

- New project card for **NetSentinel**, an AI-assisted mini SOC: screenshot of the SOC console, three layers (lab network, detection, AI analyst), six features, results (7/7 attacks, 0.4 false alerts/day, 10/10 AI verdicts, 16 tests), stack, and links to the live demo and source.
- Fully bilingual through `data-vi`.
- Checked on desktop and phone width: no sideways scroll, no console errors.

## 2026-11-10 · Share preview, favicon, changelog

- **Share cover image** (`images/og-cover.jpg`, 1200×630): the red PORTFOLIO title, the portrait cutout and the name, so a link pasted into Facebook, LinkedIn or Zalo shows a proper preview card.
- **Meta tags**: `og:image` now uses the full URL (social sites ignore relative paths), plus `og:url`, `og:site_name`, image size and alt text, `twitter:card`, `canonical`, `author`, `keywords`, `robots` and `theme-color`.
- **Favicon**: a small red "V" in SVG (`images/favicon.svg`).
- **This changelog.**

## 2026-11-10 · Project screenshots

- VietUrban (store level 10, day 5) and Giza (North–South cross-section) screenshots, each in an app-window frame with a bilingual caption.
- Click a screenshot to open it full size; close with the button, Esc or a click outside.
- The auto demo builds the screenshot frames and pauses on each one.
- Checked on desktop and phone width: no sideways scroll, no console errors.

## 2026-11-10 · VIE / ENG

- Every visible string has a Vietnamese version stored in a `data-vi` attribute; the switch swaps the text without touching layout or animation.
- The choice is remembered per visitor; browsers set to Vietnamese open in Vietnamese; `#vi` or `#en` at the end of the link forces a language.
- Buttons, the demo hint and the tab title follow the language too.

## 2026-11-06 · Skills from new projects

- Skills regrouped into Languages, AI engineering, 3D/graphics/games, Data & cloud, Infrastructure & DevOps, Working with people.
- Added GLSL, Claude tool use, agent evals, three.js, stencil-buffer rendering, Unity URP, Cloudflare Workers, Monte Carlo simulation.

## 2026-11-05 · Giza 3D project

- New project card for the Great Pyramid of Giza model (three.js, 22,994 instanced stones, muon simulation, Claude tool-use guide, 20-case agent eval).

## 2026-11-04 · Redesign

- New dark/red single-page site: cutout portrait in front of a giant PORTFOLIO title, network-packet canvas, traceroute-style experience timeline.
- VietUrban Supermarket Simulator added with figures from the final report (+61% FPS, 38/38 tests, 23 root-cause fixes).
- Auto demo: four agent cursors drag out frames and build the page section by section, then a cursor tours it; the intro builds slower so the GPA and workplace can be read.
- Previous version moved to `v1/`.
