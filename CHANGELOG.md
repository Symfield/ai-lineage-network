# CHANGELOG — Graph-Ready v1 → v1.1 (2026-08-10)

## Corrections to v1 (defects found in audit)
1. **Direction reversals** fixed against the relationship dictionary:
   - G_E025 now DeepSeek → High-Flyer (SPUN_OUT_FROM = new lab → origin)
   - G_E027 now Zhipu → Tsinghua, G_E028 now Moonshot → Tsinghua (ACADEMIC_SPINOUT_FROM = lab → university)
   - G_E037 now Google Brain → Alphabet, G_E038 now Meta FAIR → Meta Platforms (SUBSIDIARY_OF = division → parent)
2. **Person rows repaired** (G_N024–G_N030): a missing column had shifted inclusion_class/confidence/source_ids;
   rows realigned to the 16-field header. Country filled as professional base where blank.
3. **G_E029 retargeted**: Llama OPEN_SOURCE_INFLUENCE now Meta FAIR → DeepSeek (concrete recipient),
   evidence downgraded to "reported"; previously pointed at OpenAI with abstract-ecosystem description.

## Additions (August 2026 gap-filling research pass)
- **36 new nodes** (G_N031–G_N066): 16 people (Hinton, Shazeer, Schulman, Suleyman, Kai-Fu Lee, Alexandr Wang,
  Yang Zhilin, Leike, Wang Xiaochuan, Jiang Daxin, Yan Junjie, Tang Jie, Mensch, Lample, Lacroix, Zoph),
  Chinese parents (Alibaba, ByteDance, Baidu, Tencent, SenseTime) + Tongyi Lab and ByteDance Seed,
  capital/compute (Amazon, Google Cloud, SoftBank), acqui-hire targets (Inflection, Character.AI, Scale AI),
  Mistral AI, Sinovation, Sogou, MSRA, DNNresearch, CMU, Meta Superintelligence Labs.
- **79 new edges** (G_E039–G_E117), including 5 new DERIVED founder-lineage edges (Sogou→Baichuan,
  MSRA→StepFun, SenseTime→MiniMax, FAIR→Mistral, DeepMind→Mistral), each carrying primitive edge IDs
  and a derivation rule.
- **40 new sources** (S015–S054) and **10 new uncertainty items** (U011–U020).
- Previously isolated nodes de-isolated: MiniMax, Baichuan, 01.AI, StepFun, NVIDIA. Baidu remains
  deliberately edge-less pending lab-level documentation (U016).

## Vocabulary decisions made during merge (review before freeze)
- Research edge "Tang Jie ADVISED Yang Zhilin" (person→person) violated ADVISED (person→lab);
  converted to ADVISED_BY (Yang → Tang, student→advisor), evidence "reported" (U013).
- Yang Zhilin's CMU advisors (Salakhutdinov, Cohen) folded into the STUDIED_AT edge note rather
  than creating advisor person-nodes.
- Microsoft–Inflection and Google–Character.AI encoded as ACQUIRED with explicit
  "acqui-hire-without-acquisition" caveat notes (U014). Consider minting an ACQUIHIRE type.
- Pre-Alphabet "Google" actions (DNNresearch 2013, Google China 2005–09) mapped to the Alphabet
  node with notes, matching v1's handling.
- Research duplicates of already-corrected v1 edges (Zhipu/Moonshot spinouts, Llama retarget)
  were not double-added.
- Four SUBSIDIARY_OF edges added from parent_node fields (Tongyi→Alibaba, Seed→ByteDance,
  MSL→Meta, MSRA→Microsoft, Google Cloud→Alphabet) per the v1 audit rule that parent
  relationships become edges, not attributes.

## Integrity checks passed
No dangling edge references; all derived edges carry primitives; 66 nodes / 117 edges /
53 sources / 20 uncertainty rows.

## v1.2 (2026-08-11) - Mirror Grid data migration
- Seven-channel expansion: PEOPLE, METHODS, MODELS, MONEY, MACHINES + DATA + EVALUATION.
- 27 new nodes (G_N067-G_N093): 12 Mirror Grid model nodes with seven mg_* attribute columns, 6 corpus nodes, 6 benchmark nodes, Huawei, Prosperity7 Ventures, Kingdom Holding.
- 75 new edges (G_E118-G_E192): MODEL_OF; TRAINED_ON_CORPUS (documented vs reported shared-pool, U021); ALLEGED_DISTILLATION (evidence=alleged, U022); EVALUATED_ON; chip/cloud granularity (Huawei Ascend->Zhipu, NVIDIA A100->DeepSeek, TPU->GDM, Alibaba/Tencent cloud U023); Saudi cross-border capital (Prosperity7->Zhipu, Kingdom Holding->xAI).
- New vocabulary: entity_type model/corpus/benchmark; relationship_type MODEL_OF, TRAINED_ON_CORPUS, ALLEGED_DISTILLATION, EVALUATED_ON; evidence_level "alleged".
- Mirror pairings deliberately NOT encoded as edges; similarity is computable from mg_* attributes.
- Interpretive content of the Mirror Grid (Dodd/Wormser, POSIWID, neutral-party) deliberately excluded from the dataset.
- Sources S055-S065; uncertainty U021-U025.

## v1.2.1 (2026-08-11) - verification pass, first tranche
- ALLEGED_DISTILLATION scope corrected: Anthropic's 2026-02-23 disclosure names THREE labs; added G_E193 Claude->DeepSeek (~150k exchanges) and G_E194 ChatGPT->DeepSeek (OpenAI open-letter allegation, separate accuser). All remain evidence=alleged, now with primary accuser sourcing.
- Huawei->Zhipu UPGRADED: primary Zhipu announcement (GLM-Image end-to-end on Ascend, 2026-01-14).
- KHC->xAI UPGRADED: Tadawul filing, $400M Series B + $400M Series C = $800M.
- Prosperity7->Zhipu corrected: date 2023->2024-05; DOWNGRADED confirmed->strongly supported (FT-sourced, unannounced).
- NVIDIA A100->DeepSeek enriched: Fire-Flyer II, ~10k A100s, completed 2021, Liang 2023 interview.
- Remaining for research run: Alibaba/Tencent cloud-hosting primary confirmation, evaluation-landscape audit + channel verdicts, Section 17 chronology, post-March inheritance sweep.

## v1.2.1 audit fixes (2026-08-11)
- AUDIT FINDING: v1.2.1 verification patch had written Huawei/Fire-Flyer text onto G_E185/G_E186 (TPU and Alibaba-cloud edges) instead of G_E183/G_E184. Descriptions and sources reassigned correctly; topology was never wrong.
- Header label corrected: 'Graph-Ready v1.2.1 - seven channels' (was stale v1.1 cosmetic text).
- Root cause of live-site discrepancy: repo still contains the v1.1 upload; v1.2/v1.2.1 zips were delivered but never uploaded to GitHub.

## v1.3 (2026-08-11) - Paradigm view
- Spec frozen (paradigm-departure-detector v1.0-FROZEN); 12x4 coding pass executed post-freeze from primary/technical documentation; data/paradigm.csv added (codings, deltas, evidence tiers, d_paradigm).
- New 'Paradigm' tab: HAS ANYONE MOVED? matrix. Result: 9 CONVENTIONAL, 1 HYBRID (Qwen 3.5, documented 3:1 Gated DeltaNet linear/full attention), 1 SUBSTRATE-DIVERGENT (GLM-5, Ascend, paradigm unchanged), 1 INSUFFICIENT (Copilot/MAI, R unknown). A1 entropy now 0.414 bits - no longer a constant column. T/R/E remain constant across known values. MiniMax 01->M2.5 recorded as documented temporary departure + reconvergence.

## v1.4 (2026-09-14) - verified September update
- Paradigm re-score under frozen spec v1.0: Kimi K3 -> HYBRID (3:1 KDA:Gated-MLA flagship, arXiv-documented). A1 column now has TWO hybrids (Qwen 3.5, Kimi K3); entropy 0.41 -> 0.65 bits. DeepSeek V4.1-Flash: largest A2 redesign (causal encoder-decoder, CSA2, MIT) with A1 intact. MiniMax flagship-anchor error (M2.5 vs M3, shipped 06-01) logged as U026.
- New node: Cerebras (G_N094). New edges: Cerebras->OpenAI COMPUTE (reported, U028); DeepSeek->Tencent and DeepSeek->Zhipu RESEARCH_INFLUENCE (DSA method inheritance in Hy4 and GLM-5).
- Verified but deliberately NOT edges: AMD-Cerebras disaggregated offering (announced/2H2026, U027 watchlist); Tencent Hy4 Apache-2.0 770B release; GLM-5.3; Qwen3.8-27B (family releases, U029).
- Sources S067-S073 (paradigm P-refs converted to S-refs); uncertainty U026-U029. 94 nodes / 197 edges.

## v1.5 (2026-11-27) - verified November update, new channels, new layout
Research was run as eleven batch prompts plus a 24-item recheck through GPT, then checked by Claude against the sources.
Admission rule for nodes.csv and edges.csv: a change went in only if Claude opened the source (v15_check = claude) or a
second pass returned the deciding passage from a primary document (gpt-recheck). Three date-only edits rest on one pass (gpt).
Everything else GPT proposed is held in the staging ledger, not in the dataset.

### Dataset
- Column repair: 31 v1 edge rows had source refs sitting in original_edge_id and the original ID in notes; realigned.
- Sources: S019 replaced (link/title mismatch), S022 and S025 stub URLs completed.
- 8 new nodes (G_N095-G_N102): SpaceX, AMD, Broadcom, Micron, TSMC Partners, Nscale, Lambda, AMI Labs.
- Node updates: xAI (parent SpaceX, legal names), Character.AI (Chapter 11), Anthropic (listed).
- G_E074 updated (gpt-recheck): start_date, add_desc, add_src
- G_E075 updated (claude): add_desc, add_src
- G_E101 updated (claude): end_date, add_desc, add_src
- G_E013 updated (claude): add_desc, add_src
- G_E023 updated (claude): weight_type, weight_value, unweighted, add_desc, add_src
- G_E111 updated (claude): end_date, weight_type, weight_value, unweighted, add_desc, add_src
- G_E108 updated (claude): add_desc, add_src
- G_E195 updated (claude): start_date, date_precision, evidence_level, add_desc, add_src
- G_E105 updated (claude): add_desc, add_src
- G_E107 updated (claude): add_desc, add_src
- G_E106 updated (claude): add_desc, add_src
- G_E197 updated (gpt-recheck): start_date, date_precision, evidence_level, add_desc, add_src
- G_E196 updated (claude): evidence_level, add_desc, add_src
- G_E011 updated (claude): weight_value, add_desc, add_src
- G_E150 updated (gpt): start_date, date_precision, add_desc
- G_E151 updated (gpt): start_date, date_precision, add_desc
- G_E193 updated (gpt): start_date, date_precision, add_desc
- 23 new edges (G_E198-G_E220).
- Uncertainty: U003, U006 resolved; U009, U028 partly; U017, U022 updated; U030-U039 added.
- Events: EV018-EV027 added.
- New column on edges.csv: v15_check (claude / gpt-recheck / gpt / blank = not touched in v1.5).
- Totals: 102 nodes / 220 edges / 102 sources / 39 uncertainty rows / 27 events.

### Vocabulary decisions made by default (review before freeze)
- No relationship types were added or reclassified in edges.csv. GPT proposed RESEARCH_UNIT_OF for research divisions and
  LICENSE_AND_HIRE for Inflection and Character.AI; both are left as they were.
- One investment edge per investor-lab pair is kept; dated tranches go in the description. New pairs get new edges.
- xAI keeps its canonical name; later legal names are alternates. SpaceX is added as its parent.
- SpaceX.AI LLC's compute contract with Anthropic is drawn from the xAI node; Google LLC's from the Alphabet node.

### Paradigm
- NOT re-scored. paradigm.csv is unchanged from v1.4. paradigm_pending.csv lists the current flagship per family and any
  documented change in the architecture column. Kimi K3.1 Pro and MiniMax M3.1 Flash have such changes (model cards read by Claude);
  Qwen4-Max has one per Alibaba Cloud posts; GLM-5.4's source could not be read by anyone.

### New channel tables (each row carries evidence and checked_by)
- governance.csv (control: votes, appointment rights, economic interest), compute.csv (ceiling / binding minimum / expected / delivered),
  restraint.csv and frameworks.csv (release restraint events, published frameworks), objectives.csv (stated goals), ipo.csv (Anthropic IPO chronology).
- These tables include rows cited by one research pass only, labeled as such. They are not part of the lineage graph.

### Page
- Map is full width on top; channel and entity switches sit in a bar under it; the selected-node card floats over the map.
- Opens on labs, companies and parents, funders and compute providers. People, universities, models, corpora and benchmarks are off until switched on.
- New tabs: Control, Compute, Restraint, Stated goals, Anthropic IPO. Paradigm tab shows the pending list above the 2026-09-14 status.
- Edge widths now read numeric weights only; arrowheads no longer scale with line width.

### Not done
- GPT's first-run changes that were not rechecked (about 60 field changes, 35 edges) remain in v1_5-staging-ledger.csv.
- Section 8 of the IPO research report (tests of an earlier research packet) is not published.
- The interpretive commentary ("Architecture of Authority") is not in the dataset or the page.

## v1.5.1 (2026-11-28): staff moves, October and November 2026
- 7 new nodes (G_N103-G_N109): Core Automation (lab) and six people: Thariq Shihipar, Cat Wu, Trapit Bansal, Ethan Weber, Ekin Akyürek, Addy Osmani.
- 16 new edges (G_E221-G_E236): 12 EMPLOYED_AT and 4 TEAM_MIGRATION (Anthropic to OpenAI, 2 people; OpenAI to Anthropic, 1; Meta Superintelligence Labs to Core Automation, 1; Alphabet to Anthropic, 1).
- 7 new sources (S104-S110). Weber is read from his own site. Akyürek and Osmani are read from their own X profile and post as returned in search. Shihipar, Wu and Bansal are the person's own X post as quoted by several outlets; the posts themselves were not opened.
- Trapit Bansal has no destination; his Meta edge is closed and nothing is drawn after it.
- Not added: 16 moves that are flagged by a tracking account only (Morris, Blomfield, Rae, Li, Rosu, Okhonko, McCoy, Cerón Uribe, Korevec, Buchatskaya, Henderson, Beutel, Goh, Biewald, Binder, Okwodu). They wait for the person's own confirmation.
- Page: Check columns and the check legend removed from the tables. The checked_by column remains in the CSV files.
- Totals: 109 nodes / 236 edges / 109 sources / 39 uncertainty rows / 27 events.

## v1.5.2 (2026-11-28): personnel moves and role changes, July to November 2026
Source: a GPT research pass over 1 July to 28 November 2026. Rows were admitted only where Claude opened the source or read the person's or company's statement as reported by named outlets.
- 24 new nodes (G_N110-G_N133): Discovery Loop (lab), Mercor (company) and 22 people.
- 39 new edges (G_E237-G_E275). Two edited: G_E033 (Hassabis day-to-day leadership of Google DeepMind ends 2026-08) and G_E233 (Anthropic to OpenAI count 2 to 3, Austin Lau added).
- 19 new sources (S111-S129). Nine are company or founder pages opened directly (Discovery Loop, Google, Anthropic x3, OpenAI x2, Disney, plus TechCrunch on Weng). The rest are the person's or company's statement as reported; the notes column says which.
- governance.csv: 3 rows added (Long-Term Benefit Trust trustees as of 2026-10-21; Cuéllar from trustee to Chief Global Affairs Officer; Google DeepMind leadership change of 2026-08-05).
- Evidence below confirmed: Tulloch to Anthropic, Madry's and Wei's earlier OpenAI tenures, Ghemawat, Le and Vinyals leaving Google, and the Alphabet to Discovery Loop migration are "strongly supported". Luke Metz to Meta is "reported" (one source) and draws dashed.
- Exits with no destination are drawn as a closed edge and nothing after it: Jiahui Yu, Xi Yin, Jasmine Wang, Mikita Balesni, Tomek Korbak, Anthony Morris.
- The three OpenAI dismissals of October 2026 are recorded with both the company's stated reason and the researchers' dispute of it.
- Held, not added: Johannes Heidecke, Joshua Achiam, Miles Wang, Brad Lightcap, Denise Dresser, Dali Rajic, Mia Glaese, Saachi Jain (single-outlet or memo-based reports, not checked); Lin Wei, Wu Tian, Liu Jing, Pang Tianyu, Bo Liefeng, Xiao Xuefeng, Zhang Chi, Feng Jiashi, Lin Junyang, Yu Bowen, Yao Shunyu (one Chinese-language article, dates not bounded); Tom Blomfield's reported exit; the 16 tracking-account flags, all still unconfirmed on recheck.
- Leaders check: no change found for the other leaders on the chart; several Chinese founder titles rest on secondary records only.
- Page: opens with people switched on.
- Totals: 133 nodes / 275 edges / 128 sources / 39 uncertainty rows / 27 events.
