# Reilly Lab Lit Digest

A weekly scan of new and exciting papers, synthesized for your easy digestion. Just drop a paper in
slack or email it to me as a suggestion and it will get in here.

Sourced from: `#interesting_papers` `#interesting-papers_evolution` `#immune_mpra` `#joint-jax-yale` `#longevity-consortium` `#zoonomia-p` `#talks` `#xspecies-modeling` `#ukbb_crispri` `#evo_3utr` `#scmpra` `lab DM` `discovered`

---

## Week of 2026-12-27

1. **iDESC: identifying differential expression in single-cell RNA sequencing data with multiple subjects** (first: Liu; senior: Yan; *BMC Bioinformatics*, 22 August 2023).
   - The problem it names applies to any single-cell assay with replicates: when cells come from several subjects or replicates, **the subject effect is the largest source of variation**, and a test that pools cells as if they were independent is confounded by it.
   - The model is a **zero-inflated negative binomial mixed model**. The subject is a **random effect** on the log-mean, so cells from the same subject are no longer counted as independent evidence.
   - **Dropout is modeled as a function of expression level**, with information pooled across genes, instead of being treated as a fixed nuisance rate.
   - In simulations it shows **well-controlled type I error and higher power** than eleven other differential-expression methods.
   - On three real datasets from the same tissue and disease, its calls were the **most consistent between datasets**.
   - A correction to this article was published in October 2023, so read the corrected version.
   - **Why it matters here:** single-cell MPRA has the same structure, cells nested in replicates, so cell-level tests need the replicate modeled. This is a mixed-model option to weigh against pseudobulk for the scMPRA analysis, and its authors are at Yale.
   - Figure not attached: the publisher's site was down when this digest was built. Re-check next run.
   Shared `#scmpra`.
   https://doi.org/10.1186/s12859-023-05432-8

2. **Functional mapping of noncoding regulatory variants prioritizes candidate genes associated with chronic obstructive pulmonary disease** (first: Wang; senior: Gu; *bioRxiv*, 27 December 2026).
   - An MPRA of COPD-associated variants that tests **enhancer and promoter variants side by side**, and finds **310 significant enhancer variants and 53 significant promoter variants** tied to 50 protein-coding genes.
   - The two classes break different sequence features. **Enhancer variants** mostly alter **AP-1/ATF, ETS, GLIS2 and TEAD** motifs. **Promoter variants** hit **GC-rich motifs**, and some disrupt core promoter elements such as the **initiator**.
   - The gene sets barely overlap: **37 of the 50 promoter-linked genes (74%)** had no enhancer-linked variant. Screening only enhancers would have missed them.
   - One endogenous check: **CRISPRi of an enhancer lowered NTN4 expression**.
   - 13 of the 50 genes were differentially expressed in inflamed cell states from COPD patients.
   - **Why it matters here:** a direct argument for keeping promoter variants in variant libraries, which bears on the design of the immune MPRA and the UKBB follow-up work. The abstract does not say which cell type the assay ran in or how significance was corrected, so check both before citing the counts.
   - Figure not yet rendered on bioRxiv (posted today). Re-check next run.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.12.17.773522v1

3. **Systematic identification of cell-specific transcription factor activity and binding site mapping in 1644 human ENCODE chromatin accessibility datasets** (first: Shigaki; senior: Beer; *bioRxiv*, 22 December 2026).
   - Addresses the gap between predicting that an element is active and saying **which binding sites inside it do the work**.
   - **gkmPWM** is a new algorithm that pulls transcription factor binding sites out of sequence models trained on regulatory DNA.
   - Models were trained on the **full ENCODE 4 chromatin accessibility and TF ChIP-seq set** (1,644 accessibility datasets).
   - The comparison is the interesting claim: **gkm-SVM and deep networks reach comparable accuracy**, which the authors read as most TF cooperativity depending **only weakly on spacing and orientation** of sites.
   - A **gkm-DNN hybrid** does better than either alone.
   - The output is a **nucleotide-resolution, genome-wide map of predicted binding sites** across all ENCODE samples.
   - **Why it matters here:** a ready annotation layer for interpreting MPRA hits and for motif-level checks on designed sequences in `malinois-coda`. The weak-spacing claim is worth testing against the lab's own synthetic element data, where spacing can be varied directly.
   - Figure not yet rendered on bioRxiv. Re-check next run.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.12.20.770038v1

4. **Decoding context-dependent regulatory landscapes across cells, tissues and species** (first: Zeng; senior: Qiu; *bioRxiv*, 21 December 2026).
   - Asks how one variant acts in different cells of a developing organism, when most of those cells have **RNA measured but not chromatin**.
   - **ACESO** is a sequence model that learns cell states from chromatin accessibility and then **infers them from RNA profiles**, so variant effects can be predicted where accessibility was never measured.
   - Trained on **2,038,905 nuclei from 19 fetal and adult organs**.
   - Applied to **228,635 imaged cells of a human fetal heart**, predicted eQTL responses followed cardiac anatomy and placed trait-associated variants in distinct compartments.
   - The cross-species result: **conserved lineage programs do not guarantee conserved variant effects**; local sequence context drives the difference.
   - Comes with **Epione**, a toolkit that unifies 24 chromatin tools and adds eight methods for sparse single-cell data.
   - **Why it matters here:** relevant to the cross-species modeling work and to any plan to score variants in cell types the lab cannot assay. The abstract gives no benchmark against measured variant effects such as MPRA, so the accuracy of the variant predictions is the thing to look for in the full text.
   - Figure not yet rendered on bioRxiv. Re-check next run.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.12.21.775554v1

5. **Pervasive cryptic selection in the human noncoding genome** (first: Ramesh; senior: Lohmueller; *bioRxiv*, revised 20 December 2026; first posted 10 June 2026).
   - Challenges the working assumption that **sites outside conserved sequence are neutral**. If function turns over between lineages, sites can be constrained in humans and still look unconserved across the phylogeny.
   - The authors build a **statistical test for this hidden negative selection** from human polymorphism data, using the site frequency spectrum.
   - Simulations show the power depends on the **fraction of mutations under cryptic selection, the amount of sequence tested and the sample size**.
   - In 1000 Genomes data, putatively functional noncoding regions show the signal **even after removing the 70% most conserved sites**, with correction for local genomic covariates.
   - Their estimate is that mutations in **7 to 17% of the human genome** are under negative selection, against the usual figure of about 5% from comparative genomics.
   - **Why it matters here:** it questions the neutral reference sets used in selection scans, which is a live issue for DeepSweep and the 3' UTR evolution work, and it supports using functional data over conservation alone to define constraint.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.06.09.731256v2
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/12/20/2026.06.09.731256/F1.large.jpg)

6. **Dispersed transcription initiation occurs within individual promoters** (first: Olanrewaju; senior: Duttke; *bioRxiv*, 20 December 2026).
   - Most vertebrate promoters show **dispersed initiation**: many start sites spread over **40 to 150 nucleotides**, in contrast to focused initiation at one or a few sites.
   - That picture came from bulk data, so it could have been an **average of different focused start sites in different cells or on different alleles**.
   - The authors separate these with **haploid cells, diploid F1 hybrids, sex chromosome analysis and modeling**.
   - The result is that **dispersed initiation happens within a single promoter copy**. It is a real mode of initiation and not an artifact of pooling.
   - **Why it matters here:** promoter models and synthetic promoter designs should treat the spread of start sites as a property of the sequence itself. It also matters for reading CAGE-style predictions at promoter variants.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.12.18.774012v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/12/20/2026.12.18.774012/F1.large.jpg)

7. **High-resolution map of TAFAZZIN variant effects utilizing pooled CRISPR-Prime technology** (first: Serio Carrero; senior: Moffat; *bioRxiv*, 23 December 2026).
   - A **pooled saturation prime editing** screen of TAFAZZIN, the Barth syndrome gene, started on the catalytic exon and then extended to the remaining ten exons.
   - Gives **fitness measurements for 4,055 variants** at the endogenous locus, with a proliferation readout.
   - Scores separate expected loss-of-function from synonymous variants and correlate with clinical annotations and computational predictors.
   - The scores are converted by probabilistic modeling into **ACMG/AMP functional evidence strengths (BS3/PS3)**, which is the step that makes a screen usable for variant classification.
   - Two controls worth noting: effects of 727 exon 2 variants were **largely suppressed by inhibiting ABHD18**, a known suppressor, and the results **correlate with a homology-directed repair screen** of the same gene.
   - **Why it matters here:** a worked example of taking a pooled endogenous variant screen all the way to calibrated clinical evidence, which is the path noncoding assays still lack.
   - Figure not yet rendered on bioRxiv. Re-check next run.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.12.22.776078v1

8. **Upstream AUGs tune translation efficiency in Toxoplasma** (first: Peters; senior: Lourido; *Molecular Cell*, 24 December 2026).
   - Apicomplexan parasites have unusually long 5' UTRs. Ribosome profiling of *Toxoplasma gondii* shows translation efficiency is **set largely by 5' UTR features and tuned by the number of upstream AUGs**.
   - Ribosomes assemble on upstream AUGs widely but **seldom translate the upstream open reading frames**.
   - The rules were confirmed with an **MPRA of more than 30,000 synthetic 5' UTRs** in the parasite.
   - A model trained on the MPRA **predicted the translation efficiency of newly designed 5' UTRs**.
   - **Why it matters here:** a clean design-test-predict loop for UTR function with an MPRA in a non-model organism, useful as a methods reference for the lab's UTR projects.
   - Figure not attached: the journal page was not checked for a usable figure this run.
   Discovered.
   https://doi.org/10.1016/j.molcel.2026.12.005

---

## Week of 2026-11-08

1. **U-rich elements drive pervasive cryptic splicing in 3' UTR massively parallel reporter assays** (first: Dao; senior: Mustoe; *Nature Communications*, 25 July 2025).
   - Re-examines a prior 3' UTR MPRA result — that **AU-rich elements can raise or lower reporter expression depending on 3' UTR context** — and finds the context-dependence is an **artefact of the assay, not a property of the element**.
   - The mechanism is specific and checkable: **widespread cryptic splicing from an unannotated splice donor inside the GFP coding sequence** to many different acceptor sites in the reporter 3' UTRs. The "regulatory" signal was partly a splicing signal.
   - **U-rich sequences are the activator**, and they act as **potent position-dependent regulators of both 5' and 3' splice-site choice and of overall splicing efficiency** — which is why the direction of the apparent effect flips with context.
   - The consequences for expression run both ways: splicing **increased and decreased reporter output through several different mechanisms**, so the artefact cannot be corrected by a single directional adjustment.
   - The claim is not confined to one dataset — the authors present **evidence that cryptic splicing materially affects measurements in other published 3' UTR MPRAs**.
   - They offer **concrete strategies for minimising cryptic-splicing artefacts in reporter designs**, which is the part that is directly actionable.
   - **Why it matters here:** this lands exactly on the **Evo 3'UTR project**, whose manuscript outline and hit list were being assembled in `#evo_3utr` this same week. Any 3' UTR MPRA hit driven by U-rich content needs a splicing control before it is called regulatory, and the vector's GFP donor is a design detail worth checking in our own construct. Steve shared it on 11-05, a day before the manuscript template went up — the timing is not accidental.
   Shared `#evo_3utr`.
   https://www.nature.com/articles/s41467-025-62000-9
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41467-025-62000-9/MediaObjects/41467_2025_62000_Fig1_HTML.png)

2. **Synthetic MPRA perturbation supervision improves variant-effect prediction in sequence-to-function models** (first: Wang; senior: Battle; *bioRxiv*, 3 November 2026).
   - Names the real bottleneck plainly: sequence-to-function models are **trained almost entirely on the reference genome**, so they are good at predicting tracks and bad at predicting what a **variant** does — and the obvious fix, saturation-mutagenesis MPRA, exists at nowhere near the scale needed to fine-tune them.
   - The move is to **manufacture the missing supervision**: train an ensemble of **16 models on 110,359 K562 MPRA measurements**, **distil** them into a single student over elements near 1,000 genes, then use the student to **emit synthetic variant-effect labels** to fine-tune Borzoi.
   - The headline number is large: **Pearson r on CAGI5 promoter variants rises from 0.28 to 0.54** after fine-tuning on **600,000 synthetic samples across 1,000 genes** — roughly a doubling, from a model whose only new information is a distilled MPRA prior.
   - The most useful practical finding is the data-allocation one: at a fixed total variant budget, **more genes with fewer variants each beats fewer genes with more variants each**. Breadth of sequence context buys more than depth of mutagenesis.
   - Worth holding the caveat in view: the synthetic labels are a **model's** opinion of variant effects, so the ceiling is set by the teacher ensemble. This measures how much of the gap is closed by adding *variant-shaped* training signal, not by adding new experimental truth.
   - **Why it matters here:** this is the strongest argument yet for the data the lab already produces being the scarce input to everyone else's models — and it quantifies what one cell type's worth of MPRA, properly distilled, is worth. It also sharpens the design question behind **`mpac`** and **IGVF Aim 1E**: if breadth of context beats depth, a variant library should be spread across many elements rather than saturating a few.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.11.02.763699v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/11/03/2026.11.02.763699/F1.large.jpg)

3. **Systematic promoter perturbation reveals limitations of AlphaGenome gene expression predictions** (first: Sreenivasan; senior: Spielmann; *bioRxiv*, 9 November 2026).
   - Asks a question that is almost embarrassingly basic and exactly right: **does AlphaGenome know that breaking a promoter should break the gene?**
   - Design is clean and falsifiable — **2,111 promoter-gene pairs**, perturbed in silico three independent ways (**dinucleotide shuffling, GC-adjusted random substitution, N-masking**), with predicted **CAGE and RNA-seq** signals compared across **20 tissues**.
   - The result is a **dissociation between the two readouts**: promoter disruption collapses predicted CAGE (**~3 orders of magnitude under N-masking**) while predicted **RNA-seq barely moves**. On reference sequences the two tracks are strongly correlated, so the model has learned the correlation without learning the causal link that produces it.
   - Exon-level analysis localises the failure: RNA-seq signal drops **only where the disrupted sequence overlaps an exon**, and the effect **fails to propagate to downstream exons** — visible **from the second exon onward** and **worse in longer genes**.
   - The authors consider and largely reject the benign explanations (alternative initiation, shared downstream exons) as accounting for the pattern at this scale.
   - **Why it matters here:** a direct caution for every project leaning on AlphaGenome — **Isabel's epistasis fine-tuning**, Joanna's feature-importance work, and any use of predicted RNA-seq tracks as a variant-effect proxy. Predicted expression is not interchangeable with predicted initiation, and a model that passes track-level benchmarks can still fail the simplest causal test. Pair it with entry 2: synthetic variant supervision is one answer to exactly this failure mode.
   - ⚠ Figure not yet rendered on bioRxiv (posted today); re-check next run.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.11.06.764851v1

4. **Beyond a single threshold: calibration of CADD v1.7 and AlphaGenome for ACMG/AMP computational evidence across variant classes, model versions, and reference data** (first: Miranda; senior: Saavedra; *bioRxiv*, 2 November 2026).
   - Calibrates two genome-wide predictors — **CADD v1.7** and the new **AlphaGenome Variant Impact (AVI)** score — against rare ClinVar missense variants using the **ClinGen calibration method** under a prespecified plan.
   - Both reach **moderate evidence for pathogenicity and strong evidence for benignity**, and the thresholds **held on variants classified after calibration** — a genuine prospective check rather than a resubstitution estimate.
   - **AVI outperformed CADD in every comparison** and approached missense-specific predictors; using only thresholds available in **2024**, AVI gave evidence in the eventually-correct direction for **72.5%** of VUS resolved by 2026, versus **60.5%** for CADD.
   - The two warnings are the real content. **Outside missense the same thresholds fail**, producing **false-benign evidence for pathogenic noncoding variants** — precisely the class this lab works on. And **changing CADD version shifted the evidence level for a third of variants without improving discrimination**, so a threshold is only valid for the model version it was calibrated on.
   - At scale: applied to **1.2 million current missense VUS**, the calibrated predictors agreed on pathogenic-or-benign evidence for about **four in ten**, and on strong pathogenic evidence for **186 expert-panel-reviewed VUS** that could be reassessed first.
   - **Why it matters here:** read this directly against last week's **Tao/Marsh** circularity paper. That one showed computational evidence leaking into ClinVar labels; this one shows how much the evidence is worth and where it breaks. The noncoding failure is the opening: **calibrated functional measurement is what the noncoding classes are missing**, which is the case `mpac` makes.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.10.31.763309v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/11/02/2026.10.31.763309/F1.large.jpg)

5. **A compact motif vocabulary is differentially interpreted across human cell types** (first: Shen; senior: Wang; *bioRxiv*, 3 November 2026).
   - Reframes cell-type specificity as a question of **interpretation rather than vocabulary**: perhaps a shared genome generates diverse cell types not by using different regulatory words, but by **reading the same words differently**.
   - **CNN-CR**, an interpretable network predicting expression across **116 human biosamples**, finds promoter regulation is **highly compressible** — **dozens of recurrent motif families** retain most of the predictive information of much larger cell-type-specific vocabularies, and **generalise to contexts excluded from their discovery**.
   - The motifs are not model artefacts: they are **conserved at their binding sites** and **enriched at fine-mapped regulatory variants** — two independent external validations.
   - The mechanism is proposed as **two levels acting in series**: **chromatin state gates which motif instances are available**, and **reader identity determines how an accessible motif is interpreted**. ChIP-seq shows **frequent shifts in reader occupancy across cell types**, and genome-scale perturbations support context-dependent reader function.
   - **Why it matters here:** this is a direct challenge to how `malinois-coda` thinks about designing cell-type-targeting elements. If specificity lives in reader identity rather than in a cell-type-private motif lexicon, then designing for a cell type means designing for **who will read a common motif**, not hunting an exclusive one — and the same logic says a variant's effect should depend on the reader complement of the cell, which is the **IGVF Aim 1** premise stated in motif terms.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.11.01.763377v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/11/03/2026.11.01.763377/F1.large.jpg)

6. **Predicting single-molecule chromatin distribution from DNA sequence** (first: Wang; senior: Zhou; *bioRxiv*, 3 November 2026).
   - The third single-molecule sequence model in two weeks, and the most general framing: a **sequence-to-distribution (S2d)** framework that predicts **the entire probability distribution of single-molecule chromatin states** from sequence, rather than a population average.
   - The argument for doing so is mechanistic, not aesthetic — **averages hide the heterogeneity and stochasticity that the regulatory mechanism actually consists of**, so a model fit to means cannot recover it.
   - **Mola**, the single-molecule accessibility model, yields specific findings rather than only better metrics: **distinct modes of TF engagement with nucleosomes**, including a **nucleosome-trapping factor, ZNF146**, and **YY1 as the strongest +1-nucleosome-positioning factor** downstream of TSSs.
   - Long-context modelling recovers a **shared sequence basis for co-accessibility of regulatory elements and co-footprinting of TFs** — converging independently on last week's **ChAI-Net (Lee/Pollard)** and **SMFnet (Schwämmle/Krebs)** results.
   - Joint prediction of **methylation and accessibility** exposes a **sequence-driven bimodal state mediated by methylation-sensitive TFs** — bimodality being exactly the structure an averaged readout destroys.
   - **Why it matters here:** three independent groups now agree that **spacing- and co-occurrence-dependent cooperativity is readable from sequence but invisible in average accessibility**. For `malinois-coda` that is the design handle; for `brain-celltype-mpra` and IGVF Aim 2 it is the molecular reason two variants in one element should be expected to interact non-additively.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.10.29.762992v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/11/03/2026.10.29.762992/F1.large.jpg)

7. **Interrogating the regulatory function of HAQERs during human cortical development** (first: Abeykoon; senior: Pollen; *bioRxiv* v2, 5 November 2026).
   - Tests the fastest-evolved regions in the human genome (**HAQERs**) **in their native genomic context** during cortical development, rather than in a reporter — the step the field has been missing.
   - **50 HAQERs have accessible chromatin in developing human cortex**, and these **largely arose from previously unconstrained ancestral sequence** — new function built on sequence that was not doing anything, not repurposed from constrained elements.
   - Necessity, not just activity: an **all-in-one CRISPRi lentiviral vector** linked **26 HAQERs to nearby target genes** across cell types **and Wnt-pathway activation contexts** — i.e. the readout is explicitly **context-dependent**, which is the design most enhancer-perturbation papers skip.
   - The mutational mechanism is the striking part: HAQERs active in cortical development and carrying human-specific epigenomic marks are distinguished by **rapid CpG gain**. **107 HAQERs have ≥17 human-specific CpG gains per kb** ("HAQER CpG Beacons"), and these arose through **GC-biased gene conversion with evidence that selection preferentially fixed the CpG sites** — a non-adaptive mutational process supplying the raw material, with selection sorting it.
   - **CHL1 and DPP10**, both implicated in human neurological disorders, each harbour **two gene-linked CpG Beacons**.
   - **Why it matters here:** this is the lab's own territory from a neighbouring angle — human-specific regulatory change in corticogenesis, now with native-context CRISPRi necessity tests and target genes attached. The **Wnt-context design is the best external precedent for IGVF Aim 1's environment-dependence logic**, and gBGC-driven CpG gain is a mechanism the `archaic-introgression` and constraint work should account for when interpreting fast-evolving regions. Note the figure is taken from the v1 path; the v2 HTML is still a stub.
   Discovered.
   https://www.biorxiv.org/content/10.1101/2025.11.30.691411v2
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2025/12/01/2025.11.30.691411/F1.large.jpg)

8. **Uncertainty-aware personalised gene expression prediction improves cell-type-specific association testing** (first: Styll; senior: Cai; *bioRxiv*, 9 November 2026).
   - Goes after the two weaknesses that make personalised sequence-to-expression models hard to use downstream: **effect-sign accuracy is poor**, and **predictive uncertainty is simply not quantified**.
   - **ATTICUS** pairs personalised sequence representations with **uncertainty-aware** prediction, and transfers regulatory structure learned in bulk pretraining to **cell-type-specific** prediction **without needing genotypes paired with single-cell expression** — which is what makes it usable, since that paired data barely exists.
   - Across blood and brain cell types in **OneK1K and ROSMAP** it roughly **doubles expression-prediction correlation relative to scPrediXcan** and **substantially improves sign accuracy**.
   - Propagating uncertainty into **TWAS** is the real contribution: applied to **systemic lupus erythematosus and Alzheimer's disease**, it finds **more associations with greater cell-type specificity and stronger directional concordance, and reduced statistical inflation** — more hits *and* less inflation is the combination that usually cannot be had.
   - **Why it matters here:** the counterpoint to last week's **Kashyap/Shen** finding that AlphaGenome still loses to an elastic net trained on individual-level data. The lesson stacking up is that **personal-genome training plus calibrated uncertainty** is what makes these models usable for association testing — relevant to how the IGVF genetic-background aim proposes to turn predictions into trait inference.
   - ⚠ Figure not yet rendered on bioRxiv (posted today); re-check next run.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.11.06.764604v1

---

## Week of 2026-11-01

1. **Variant effect predictors are shaping the ClinVar classifications used to train and evaluate them** (first: Tao; senior: Marsh; *bioRxiv*, 27 October 2026).
   - The circularity everyone suspected now has a measurement. Points-based classification standards let **computational evidence carry enough weight to move a variant out of VUS with little other support** — so predictions help set the classifications that are later used to train, benchmark and calibrate predictions.
   - The signature is visible in the data, not just in principle: among **rare missense variants from a single major submitter**, likely-benign calls **shifted markedly toward more benign scores** and show a **sharp step change exactly at the calibrated moderate-evidence threshold of BayesDel_noAF**. A discontinuity at the decision boundary is the fingerprint of the threshold being *used*, not of biology.
   - The contamination is not confined to the tool that was used: the signal appears across **nearly all 52 predictors examined**, including **population-free models unlikely to have been used in classification** — the authors attribute this to **shared evolutionary information** across predictors. You cannot escape it by swapping in a model that wasn't in the room.
   - The consequence for benchmarking is the sharp one: **temporal holdouts do not fix this**. Splitting by date assumes the later labels are independent of the model; here they are downstream of it, so a "held-out" set is partly the model's own output.
   - Recommendations are concrete and adoptable: **ClinVar submissions should record the evidence criteria and the computational tools behind each classification in a standardised format**, and the field should lean harder on **classification-independent benchmarks** — i.e. functional assays.
   - **Why it matters here:** this is the strongest available argument for what `mpac` and the MPRA programme actually sell. If ClinVar labels are partly model-derived, then **experimentally measured allelic effect is the classification-independent ground truth the paper is asking for** — MPRA/saturation-mutagenesis data is not just another feature to feed a predictor, it is the thing that breaks the feedback loop. It also sets a standard we should hold ourselves to when we benchmark our own variant-effect models against ClinVar.
   Shared `#interesting_papers`.
   https://www.biorxiv.org/content/10.64898/2026.10.24.761512v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/27/2026.10.24.761512/F1.large.jpg)

2. **A comprehensive map of the sequence basis of transcription initiation in humans** (first: He; senior: Kundaje; *bioRxiv*, 30 October 2026).
   - Takes **transcription initiation as the readout** rather than accessibility or expression — a defensible choice, since initiation is what actually distinguishes an active enhancer or promoter from an open but silent one.
   - Scale is the contribution: an atlas of **efficient, interpretable deep-learning models trained on 200+ initiation-profiling experiments** spanning **all major human organs and many cancer types**.
   - The claim is two-part and worth separating: the models **predict initiation patterns accurately from local DNA sequence**, *and* they **decode the sequence determinants** of those patterns across cellular contexts — prediction plus interpretation, which is where most sequence-to-function work stops at the first half.
   - "Local sequence" is the quiet constraint: initiation position and strength being recoverable from nearby sequence bounds how much of promoter choice needs long-range information.
   - **Why it matters here:** directly relevant to `parm-2026-promoter-grammar` and to `malinois-coda`. Initiation-site prediction is a more mechanistically specific target than bulk activity, and a cross-organ interpretable model is exactly the kind of prior that could nominate designed-promoter variants for synthetic-CRE work. Also a natural external benchmark for the context-specific sequence-to-expression models proposed in **Aim 1E of the new IGVF Interaction Center aims**.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.10.29.762743v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/30/2026.10.29.762743/F1.large.jpg)

3. **ChAI-Net learns a regulatory code for chromatin co-accessibility** (first: Lee; senior: Pollard; *bioRxiv*, 31 October 2026).
   - Starts from a measurement most accessibility work throws away: **single-molecule long-read footprinting** gives near-nucleotide-resolution chromatin fibre structure on **individual molecules**, so TF-binding coordination and nucleosome positioning are visible instead of averaged out.
   - The quantity modelled is the right one — **how often a pair of positions is simultaneously accessible on the same molecule** — and **ChAI-Net predicts these locus-specific co-accessibility maps from DNA sequence alone** in mouse ES cells.
   - The payoff is the part that bulk methods structurally cannot deliver: the model learns **distinct motif combinations underlying co-accessibility within enhancers, promoters and CTCF sites**, and **many of these motifs are missed when modelling average accessibility** — i.e. they matter specifically for *coordinated* binding, not for whether the region is open.
   - The learned grammar is explicitly syntactic: **motif orientation, spacing, positioning and co-occurrence** all drive co-accessibility, recovered by interpretation and in-silico perturbation rather than asserted.
   - **Why it matters here:** cooperativity is the mechanism `malinois-coda` has to exploit to design cell-type-specific elements, and averaging is precisely how most training data hides it. For `brain-celltype-mpra`, it also suggests that two variants in the same element may act non-independently through co-binding — which is **the Aim 2 (co-occurring, non-additive) hypothesis of the IGVF Interaction Center aims, stated at the molecular level.**
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.10.29.762938v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/31/2026.10.29.762938/F1.large.jpg)

4. **SMFnet reveals principles of combinatorial transcription factor assembly** (first: Schwämmle; senior: Krebs; *bioRxiv*, 31 October 2026).
   - Names the modelling failure directly: a single regulatory sequence supports **multiple configurations of TF and nucleosome occupancy**, and predictive accessibility models **collapse these distinct molecular states into a population average** — so the thing that explains opening is averaged away before modelling starts.
   - The method is generative rather than regressive: **SMFnet is a diffusion model that predicts the full distribution of single-molecule accessibility profiles from sequence**, with a companion tool, **PRISM**, that attributes individual molecular states to sequence features.
   - The validation is the strong part — **experimentally perturbing the implicated motifs redistributes the molecular states as SMFnet predicted**, which is what licenses reading those states as genuine TF-dependent configurations rather than model artefacts.
   - In-silico motif screens then yield mechanism: **individual TFs have distinct opening signatures**, differing in **accessible-region width and nucleosome-positioning precision even at matched accessibility levels** — so equal "openness" can mean quite different molecular events.
   - Combinations are **partner- and spacing-dependent**, the same syntax conclusion ChAI-Net reaches from a different direction. Two independent single-molecule papers landing on spacing-dependent cooperativity in one week is a real signal.
   - **Why it matters here:** a generative distribution-over-states model is a better match to what an MPRA actually measures (a population of molecules) than a point prediction is. Note **Kundaje is a co-author here and senior on entry 2** — worth watching as a coordinated line of work.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.10.30.762954v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/31/2026.10.30.762954/F1.large.jpg)

5. **Scooby-2: fine-tuning AlphaGenome for single-cell genomic track prediction** (first: Hingerl; senior: Gagneur; *bioRxiv*, 29 October 2026).
   - Identifies AlphaGenome's practical ceiling: it outperforms Borzoi on most track and variant-effect benchmarks but still **predicts tracks only for predefined, mostly bulk-derived cell types and tissues**.
   - The fix is deliberately modest and reusable: **AlphaGenome plus a cell-specific decoder**, trained with **parameter-efficient fine-tuning**, to predict **single-cell RNA-seq coverage and chromatin accessibility** from sequence — shipped with implementation, training pipeline and inference scripts.
   - Gains are real but incremental on expression: **Pearson 0.56 vs Scooby's 0.53** for cell-type-specific expression differences on the NeurIPS bone-marrow dataset.
   - The variant result is the one that matters more: with the distilled AlphaGenome backbone, **concordance with fine-mapped eQTLs from OneK1K rose from 0.37 to 0.47 Spearman** — and the authors note this is **consistent with AlphaGenome's own margin over Borzoi**, i.e. the backbone improvement carries through to single-cell variant effects rather than being lost in the decoder.
   - **Why it matters here:** `xspecies-modeling` and `brain-celltype-mpra` both need cell-type-resolved variant effects, and this is a cheap, published recipe for getting them out of a frontier model without retraining it. Read alongside entry 6 — one paper shows the backbone transfers, the other shows where it still fails.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.10.28.762238v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/29/2026.10.28.762238/F1.large.jpg)

6. **AlphaGenome Enhances Personal Gene Expression Prediction but Retains Key Limitations** (first: Kashyap; senior: Shen; *bioRxiv* v3, 29 October 2026).
   - Tests sequence-to-function models on the task they have been most criticised for — **predicting expression differences between individuals**, not between genes or tissues.
   - The comparison is carefully powered: across **1,000 genes and 11,471 eligible gene–tissue pairs**, AlphaGenome significantly beats Enformer for **3,103 pairs** against Enformer's **828** — a **win ratio of 3.75**, backed by a **global permutation test (P = 2.0e-4)** and a **median correlation difference of only 0.046**.
   - That gap between a lopsided win ratio and a tiny effect size is the honest result: **AlphaGenome is reliably better and still barely better**.
   - The deflating comparison is the important one: **pretrained AlphaGenome substantially underperforms Elastic Net and Random Forest trained on individual-level data**. A frontier sequence model loses to ordinary regression when the regression gets to see real people.
   - **Why it matters here:** a useful corrective to read against the IGVF aims. If pretrained models trail simple models trained on individual-level data at baseline, then **predicting *interaction* effects — environment, haplotype, genetic background — is further out of reach still**, which strengthens rather than weakens the case for measuring them by MPRA. Pair with entry 5 as this week's two-sided read on AlphaGenome.
   Discovered.
   https://www.biorxiv.org/content/10.1101/2025.08.05.668750v3
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/29/2025.08.05.668750/F1.large.jpg)

7. **Genetic variants within silencer elements shape human blood cell phenotype diversity** (first: Tan; senior: Pang; *bioRxiv* v2, 27 October 2026).
   - Goes after the half of the regulatory genome that non-coding variant work routinely skips: **silencers**, whose variant effects are poorly defined compared with enhancers.
   - The assay is an MPRA-shaped one — **ReSE, a high-throughput silencer screen** — applied to sequences spanning **14,720 non-coding variants from fine-mapped loci for 15 blood-cell traits**.
   - Hit rate and direction are both reported: in K562, **805 variants with differential silencer activity**, split **425 loss-of-silencer-function and 380 gain-of-silencer-function** — gains are nearly as common as losses, which argues against treating silencer variants as a purely disruptive class.
   - The validation ladder is the right one and goes further than most: **luciferase confirms allele-dependent repression**, **endogenous editing changes nearby gene expression**, and the **rs2857078 alternative allele downregulates globin expression and reduces mature erythrocyte markers on erythroid differentiation** — reporter → locus → cellular phenotype.
   - The prioritisation result is the one to steal: integrating **single-cell haematopoietic chromatin accessibility with evolutionary conservation** recovered functional silencer variants **despite low fine-mapping PIPs** — statistical fine-mapping was systematically missing them.
   - **Why it matters here:** direct methodological sibling to `mpac`. The low-PIP finding is a concrete argument for not using PIP as the gate on an MPRA panel, which bears on how the **IGVF Aim 1/2 variant panels get nominated** — and silencers are an obvious gap in the lab's own element libraries.
   Discovered.
   https://www.biorxiv.org/content/10.1101/2025.01.13.632723v2
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/27/2025.01.13.632723/F1.large.jpg)

8. **Robustness of the inference of the distribution of fitness effects to selective sweeps** (first: Wade; senior: Lohmueller; *bioRxiv*, 27 October 2026).
   - Audits an assumption built into every DFE inference: the standard two-step recipe **fits a demographic model to putatively neutral sites, then infers the DFE from selected sites conditional on it**, assuming **sites are independent** and that **population-size change affects neutral and selected sites equally**. Sweeps violate both, because hitchhiking distorts the SFS and may distort it differently at the two site classes.
   - The test is a simulation audit of **fitdadi** against a **known** DFE, under varying sweep conditions and with a flexible demographic model — so failure is measurable rather than argued.
   - The headline is reassuring and specific: when SFS are sampled **immediately after fixation of a beneficial mutation**, the **demographic model absorbs the sweep as a population expansion** and the DFE is still recovered reasonably well. The nuisance parameter does the work.
   - The failure modes are named: performance **declines at lower recombination rates** and **when using the unfolded SFS**, leading to **overestimation of the strength of purifying selection** — a directional bias, which is worse than noise.
   - Under **recurrent sweeps at rates consistent with human polymorphism and divergence**, the demographic model again captures the distortion.
   - **Why it matters here:** lands in the middle of this week's `deepsweep2` argument. The lab spent the week establishing that empirical-vs-simulated density differences are properties of the **demographic models** (Ne, recombination rate) rather than bugs — and this paper says a flexible demographic model is exactly what absorbs sweep distortion, **except at low recombination and with unfolded spectra**. Those two caveats are worth checking directly against the per-demographic-model component-score distributions Steve asked for before training.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.10.25.761705v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/27/2026.10.25.761705/F1.large.jpg)

---

## Week of 2026-10-25

1. **Reconstructing human gene regulatory evolution using deep learning** (first: Yamada; senior: Kaessmann; *bioRxiv*, 23 October 2026).
   - Attacks the oldest problem in human regulatory evolution with the one thing that was always missing: **functional data for lineages you cannot assay**. Great-ape CRE data is scarce and extinct-hominin data is impossible, so the field has been stuck inferring function from conservation.
   - The move is to **substitute a model for the missing experiment**: AlphaGenome predicts cis-regulatory effects for **~17 million single-nucleotide substitutions specific to the human lineage**, across **305 tissues and cell types**.
   - The headline number is **71,345 predicted cis-regulatory gains**, and critically they **lie mostly outside human accelerated regions** — the HAR-centric view of human regulatory novelty is capturing only a slice.
   - Mechanistically the gains split two ways, and the **more common route is co-option**: a CRE already accessible in some *other* tissue gets recruited, rather than a brand-new element arising from scratch. Gains are enriched for **distal enhancers** and for target-gene functions matching the tissue — the signal is tissue-coherent, not scattered.
   - The causal claim is tested, not asserted: genes linked to more gains are **more likely to be upregulated in humans**, and **in silico reversion to ancestral alleles** traces individual upregulations back to **single substitutions that create TF binding motifs**.
   - The archaic comparison is the sharpest result: against Neandertal and Denisovan genomes, **nearly all gains now fixed in humans predate the archaic split** — yet **a few modern-human-specific gains contribute disproportionately** to upregulation. Most of "human" regulatory evolution is actually hominin regulatory evolution.
   - **Why it matters here:** this is the paper `archaic-introgression` and `xspecies-modeling` would have written with a model instead of an assay, and it is a direct precedent for using a sequence-to-function model as the primary evidence rather than a prioritisation step. It also sets up the obvious MPRA test — the in-silico reversions that create a motif are exactly the constructs we can build and measure.
   Shared `#zoonomia-p`.
   https://www.biorxiv.org/content/10.64898/2026.10.22.760916v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/23/2026.10.22.760916/F1.large.jpg)

2. **Predicting cell-state-specific gene regulation from DNA across species** (first: Liu; senior: Greenberg; *bioRxiv*, 20 October 2026).
   - States the field's split cleanly: **sequence-to-function models read DNA but treat cell state as a fixed categorical label**, while single-cell foundation models represent cell state but never see sequence. Neither can answer "what does this sequence do in *this* cell right now."
   - **Bolero** closes the gap by **conditioning model parameters on atlas-scale cell-state embeddings** (plus other biological variables) to predict accessibility and transcript abundance from DNA — cell state becomes a continuous input, not a one-hot column.
   - Scale is the enabling ingredient: **10.7 million cells, 33 datasets, six mammals**.
   - The payoff is resolution between *near* states — it separates **cortical regional and developmental gradients**, the distinctions a fixed-label model collapses by construction.
   - The most useful property for us: **extrapolating the cell-state embedding predicts states absent from training**, and an **AP-1 activity score as a continuous conditioning axis** predicts activity-regulated chromatin changes **without any stimulation data**. It also reconstructs the **cooperative grammar of AP-1 motif identity and spacing**, and generalises to **species held out of training**.
   - **Why it matters here:** this is the most direct methodological competitor-and-template for `xspecies-modeling`, and it reframes a question Erin is actively working — held-out-species performance — as a conditioning problem rather than a retraining problem. Cell-state conditioning is also exactly what `brain-celltype-mpra` needs to trace a non-coding variant to the cell type where it acts.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.10.19.760026v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/20/2026.10.19.760026/F1.large.jpg)

3. **Regulation by partition predicts enhancer target selection in mammalian genomes** (first: Valgardson; senior: Wysocka; *bioRxiv*, 23 October 2026).
   - Asks the question every enhancer-gene map assumes away: given many promoters in reach, **how does an enhancer choose**?
   - **SPIE-seq** is the right experiment for it — **piggyBac-mediated enhancer insertion** at thousands of positions with an **allele-specific readout**, so the enhancer is the manipulated variable and the locus is the background. **724 clonal lines, 29,954 mapped insertions, 18,440 enhancer-gene pairs** with detected effects.
   - The central result inverts the usual framing: **genomic context, not enhancer identity, dominates target choice**. Different enhancers at the same position hit nearly the same targets; the *same* enhancer at different positions in one locus hits discordant promoters.
   - Distance-decay is real but **similar on average across all tested enhancers**, with locus-specific response-curve shapes — so a generic distance prior is a decent null and a poor explanation.
   - The competitive finding is what kills the independent-promoter model: even at **promoter-dense loci an enhancer activates only one or two** targets, and **promoter skipping increases as competitors accumulate** — incompatible with promoters responding independently on intrinsic features alone. The **Regulation-by-Partition** model formalises this as the enhancer allocating finite output among promoters.
   - **Why it matters here:** `mpac` and the UKBB CRISPRi screen both interpret a CRE→gene link as a property of the pair. If output is partitioned competitively, the *same* CRE perturbation has a different expected effect depending on what else is in the neighbourhood — a concrete reason some well-powered CRISPRi negatives may be real-but-outcompeted rather than inactive.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.10.23.761042v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/23/2026.10.23.761042/F1.large.jpg)

4. **Leveraging genomic deep learning models for the prediction of noncoding variant effects** (first: Kathail; senior: Ioannidis; *Nature Genetics*, 21 October 2026).
   - A review, and a timely one: it separates the two model families that get conflated in practice — **supervised sequence-to-activity models** (chromatin state, expression from sequence) and **self-supervised genomic language models** — and treats them as different tools with different failure modes.
   - Most of the value is in the **evaluation taxonomy**: it categorises the kinds of ground truth used to judge variant-effect predictions, which is precisely where the field's claims diverge from its benchmarks.
   - The honest conclusion is a scoping one — it identifies **the settings in which current models are actually useful**, rather than reporting a global win.
   - **Why it matters here:** this is the literature backdrop to the ASHG session Steve attended this week ("Promise and Peril of Sequence-to-Function Models"), and to the observation in `#ashg2026` that **personalised-genome RNA correlation with Borzoi came in around r ≈ 0.04** while **high-magnitude predictions remain accurate** — a filter nobody is applying. A review that formalises "useful where?" is directly usable in the `mpac` and GREGoRi framing.
   Shared `#interesting_papers`.
   https://www.nature.com/articles/s41588-026-02769-7
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41588-026-02769-7/MediaObjects/41588_2026_2769_Fig1_HTML.png)

5. **Trait Causal Models: from GWAS, perturbations, and omics to predictive models of human biology** (first: Dann; senior: Pritchard; *Zenodo preprint*, 16 October 2026).
   - A position piece with a specific thesis, not a survey: GWAS is uniquely good at establishing **causal** variant/gene→trait links, but **mechanistic insight at genome scale** does not follow from association, and the gap is structural rather than a matter of sample size.
   - The argument is that **high-throughput perturbation data and observational omics are complementary in kind** — perturbation supplies directed effects, omics supplies the state space, GWAS supplies the causal anchor — and the next generation of models should be **formal, mechanistic and causal**, linking genes → pathways → cell/tissue biology → traits.
   - **Why it matters here:** this is the explicit framework for what the lab is already doing piecemeal — MPRA and CRISPRi as the perturbation layer, GWAS/UKBB as the causal anchor. Worth reading as a statement of what the `mpac` and UKBB CRISPRi work is evidence *for*, beyond variant lists.
   - ⚠ Zenodo deposit carries a PDF only; no extractable figure URL.
   Shared `#interesting_papers`.
   https://zenodo.org/records/23426258

6. **PETRO enables robust estimation of on-target perturbation effects in Perturb-seq** (first: Sun; senior: Keleş; *bioRxiv*, 21 October 2026).
   - Targets an assumption buried in every Perturb-seq pipeline: **multiple guides per target are treated as replicates**, so off-target effects get averaged in rather than averaged out.
   - **PETRO** recovers the on-target effect while allowing, **per outcome, an unknown minority of guides to have arbitrary off-target effects** — a majority-support estimator rather than a pooling estimator.
   - The diagnostic finding is the alarming one: **sequence-associated off-target bias persists after pooling cells across guides**, and in one CRISPRa dataset it **nearly doubled after applying a published guide filter** — the standard cleanup step made it worse.
   - Power is not traded away: in simulation PETRO **nearly matches pooling when there are no off-target effects**, while **pooling stays biased as cell numbers grow** — more cells do not fix a bias, which is the whole point.
   - The real-data demonstration bites: in cortical Perturb-seq, **most ZNF219 pathway enrichments from pooling rested on a single guide** and did not survive majority-supported aggregation.
   - **Why it matters here:** directly applicable to the UKBB CRISPRi screen. This week's `#ukbb_crispri` thread was about MOI tails in HepG2, guide-UMI distributions and whether to filter no-guide cells — PETRO is an argument that the **aggregation rule matters as much as the filter**, and a one-guide-driven hit is a specific failure mode worth checking in our own calls.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.10.15.759256v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/21/2026.10.15.759256/F1.large.jpg)

7. **Ancient genomes chronicle the history of adaptive evolution in East Asia** (first: Ju; senior: Fu; *bioRxiv*, 23 October 2026).
   - Uses **2,236 ancient East Asian genomes** — one of the largest such datasets — to do what modern-only scans cannot: **reconstruct allele-frequency trajectories through time and space** rather than inferring selection from present-day haplotype structure.
   - The design innovation is the covariate: historical **farming intensity** built from **1,220 archaeobotanical sites**, turning "did agriculture drive this?" into a testable environmental association rather than a narrative.
   - The result pushes timing earlier than the standard story: selection at **FADS1, FUT2 and OCA2 began before the Neolithic** — these are not agricultural adaptations in the simple sense.
   - The strongest genome-wide signal is **rs1229984 at ADH1B**, with **heterogeneous timing and strength across East Eurasia** and evidence for a **southern origin**; **ADH1B*48His is positively associated with wheat farming**.
   - **Why it matters here:** this is the time-stratified version of the selection inference `deepsweep2` is building toward, and a useful external benchmark — the heterogeneity across demographic histories is precisely the per-demographic-model variation Tian and Arya spent this week arguing about in the simulation training set.
   Discovered.
   https://www.biorxiv.org/content/10.64898/2026.10.16.759767v1

8. **Decoding the naked mole-rat genome, telomere to telomere** (first: Sokolowski; senior: Balmus; *bioRxiv*, 16 October 2026).
   - A **diploid, haplotype-resolved T2T assembly** of the longest-lived rodent, annotated with transcriptomes from **23 tissues** — and paired, importantly, with a long-read assembly of the **Cape dune mole-rat**, a *shorter-lived solitary relative*, so comparisons have a matched control rather than a distant outgroup.
   - The assembly resolves the parts that defeat short-read references: **satellite-free centromeres, the Y chromosome, and a structurally polymorphic 25-Mb region of chromosome 15**.
   - Comparative analysis yields specific mechanistic candidates rather than gene-list enrichment: **gene losses that uncouple sperm motility from fertility** (including *Irgc*) and **duplications linked to immunity and reproduction**.
   - **Why it matters here:** a reference-quality genome plus a matched short-lived sibling species is the substrate the Longevity Consortium (NIA U19) comparative work needs, and the kind of resource `xspecies-modeling` can train on. The eusociality/cancer-resistance phenotypes are only interpretable against exactly this sort of controlled comparison.
   Shared `#longevity-consortium_p2_internal`.
   https://www.biorxiv.org/content/10.64898/2026.10.14.758906v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/16/2026.10.14.758906/F1.large.jpg)
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/16/2026.10.14.758906/F1.large.jpg)

---

## Week of 2026-10-18

1. **Cis-regulation and natural selection in the evolution of human DNA methylation** (first: Ma; senior: Fraser; *bioRxiv* v3, 29 September 2026).
   - Asks the question that methylation-divergence papers usually skip: not *which* CpGs differ between human and chimpanzee, but **whether the difference is encoded in the sequence itself (cis) or imposed by the cellular environment (trans)**.
   - The design is the point. **Fused human–chimpanzee hybrid cells** put both genomes in one shared nucleus and one shared trans environment, so any methylation difference that survives is **cis by construction** — no cross-species normalisation needed.
   - Across six cell types, **methylation divergence is predominantly cis-driven**, and in a subset is traceable to **local CpG gains and losses** — sequence change creating or destroying the substrate directly.
   - The **minority trans-divergent regions are enriched for specific TF motifs** (**FOXM1** named), i.e. the trans signal is not diffuse noise but a handful of upstream regulators redistributing methylation.
   - The functional result is appropriately hedged: **methylation has no consistent global relationship with transcription**, but methylation–expression coupling is **stronger precisely at genes with cis-regulatory divergence** — the two kinds of divergence co-occur rather than one causing the other.
   - **Lineage-specific selection on promoter methylation is detected at whole-pathway level**, including pathways tied to human-specific traits such as speech and cognition — a pathway-level selection test rather than per-site, which is the right unit given per-CpG noise.
   - **Why it matters here:** this is the methylation analogue of the cis/trans logic `xspecies-modeling` applies to expression, and the hybrid-cell design is the cleanest available control for the trans confound that complicates every cross-species MPRA comparison. The CpG gain/loss mechanism is also directly testable in our own data — an emVar that creates or destroys a CpG is a mechanistic hypothesis we can read off sequence today.
   Shared `#interesting_papers`.
   https://www.biorxiv.org/content/10.64898/2026.01.20.700710v3
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/09/29/2026.01.20.700710/F1.large.jpg)

2. **Transcriptome-wide profiling of alternative splicing regulators with CRISPore-seq** (first: Müller; senior: Sanjana; *bioRxiv*, 25 November 2025).
   - Names a real blind spot: **single-cell CRISPR screens quantify genes, not isoforms**, so every splicing phenotype is invisible to the standard Perturb-seq readout.
   - **CRISPore-seq** couples pooled CRISPR perturbation to **joint short- and long-read transcriptomics**, capturing guide identity, gene expression, **full-length transcripts** and surface protein in the same cell.
   - The resolution gain is concrete: **long reads recover 80% more transcript isoforms than short reads**, and nearly every long read maps to a **unique** isoform rather than an ambiguous gene-level bin.
   - Applied to **knockdown of 15 RNA-binding proteins**, yielding thousands of perturbation-driven alternative splicing events; **exon skipping dominates**, and skipped exons are **enriched for binding sites of the perturbed RBP** — the internal consistency check that makes the hits believable.
   - A full mechanistic chain for one hit: loss of the **Nager-syndrome spliceosomal factor SF3B4** causes **CCND1 exon 2 skipping**, which blocks **CDK6 holoenzyme formation** and arrests the **G1–S transition** — and **re-expressing the exon-containing CCND1 isoform rescues both** complex formation and proliferation.
   - ⚠ Posted November 2025, so not new to the literature — it is here because the lab surfaced it this week, not because it is fresh.
   - **Why it matters here:** this is the isoform-resolved counterpart to the UKBB CRISPRi screen. Our CRE→gene linkage is read at gene level, so any perturbation whose true effect is a splice change currently reads as a weak or null hit. Ryan's question in `#ukbb_crispri` — whether Parse sciRNA-seq alone could get there — is exactly the cost/benefit this paper frames.
   Shared `#interesting_papers` `#ukbb_crispri`.
   https://www.biorxiv.org/content/10.1101/2025.11.25.690515v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2025/11/25/2025.11.25.690515/F1.large.jpg)

3. **Decoding super-enhancer regulatory grammar and pathogenic gain-of-function variants directly from DNA sequence** (first: Liang; senior: Liu; *bioRxiv*, 14 October 2026).
   - Reframes super-enhancer discovery from an **assay result into a sequence prediction**: SEs are currently *defined* by H3K27ac ChIP-seq, so they cannot be found in any cell state nobody profiled, and their sequence grammar is unknown by construction.
   - **Borzoi-SE** treats SE calling as **hierarchical, cell-type-resolved genomic object detection** on top of Borzoi, from long-range sequence across **90 human lineages** — the object-detection framing is what lets it emit SE *boundaries* rather than per-base tracks.
   - Base-resolution attribution **recovers the known lineage-defining master TFs** per cell type without being told them — the sanity check that the grammar it learned is the real one.
   - The most interesting finding is about shared elements: **SEs shared across lineages show lineage-dependent motif usage**, i.e. the same DNA supports different programmes in different cells. Sharing an element is not sharing a mechanism.
   - **In silico ablation of the β-globin SE recovered the known functional hierarchy**, naming **HS2** as dominant — and they **confirmed it by CRISPRi**, which is the step most in-silico-ablation papers omit.
   - **Trained with no variant-effect labels**, it still nominated **gain-of-super-enhancer variants**: at **CHRM2**, a single nucleotide creates a *de novo* **glucocorticoid-receptor motif** that potentiates adjacent **MEF2** syntax and nucleates a cardiac SE, with population-genetic support via resting heart rate and PR interval.
   - **Why it matters here:** gain-of-function regulatory variants are the class `mpac` systematically under-calls — our MPRA reads allelic skew in a fixed window, not the creation of a new element. A zero-shot creation-of-motif predictor, validated on an endogenous locus, is a direct complement, and the lineage-dependent-motif-usage result is a caution for any synthetic design that reuses a "shared" enhancer across target cell types.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.10.11.756618v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/14/2026.10.11.756618/F1.large.jpg)

4. **Spatiotemporal AI modeling of gene regulation and variant effects in the developing human brain** (first: Hao; senior: Troyanskaya; *bioRxiv*, 11 October 2026).
   - Attacks the data-scarcity problem head-on: the cell types that matter most for neurodevelopmental disease are **transient fetal populations** with the least training data, which is exactly where sequence models are weakest.
   - **Seal** is an interpretable **transfer-learning** framework giving expression and variant-effect predictions at **26 brain regions × 30 cell types × 7 developmental stages** — transfer is the mechanism by which the data-poor stages borrow from the data-rich ones.
   - Handles **both germline and somatic** variants, and interprets them by **linking the variant to the transcriptional regulators active in that specific region/stage** rather than returning an unexplained score.
   - Applied to GWAS, it **localises risk to particular cell types and developmental windows** across **six neuropsychiatric conditions**, and reports regulatory architectures that are partly shared, partly distinct, and **align with clinical trajectories** — an external check the model was not fit to.
   - In **Simons Simplex Collection** autism WGS, Seal finds a significant burden of **de novo regulatory variants in transient fetal excitatory neurons** — a cell-type- and stage-specific burden that a bulk or adult-tissue analysis would average away.
   - **Why it matters here:** this is the closest published analogue to the `brain-celltype-mpra` thesis, arrived at computationally. The SSC de novo result is directly adjacent to Thanh Thanh's somatic/de novo MPRA work, and the plan floated this week to run AlphaGenome over the full ~200k de novo set should be benchmarked against Seal rather than against a generic adult-tissue model.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.10.09.757610v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/11/2026.10.09.757610/F1.large.jpg)

5. **Benchmarked sequencing methods reveal hidden mosaic variation in the human brain** (first: Weng; senior: Gleeson; *bioRxiv*, 13 October 2026).
   - A methods-honesty paper: **four duplex sequencing methods plus bulk and single-neuron WGS on matched human brain tissue**, which is the comparison everyone cites informally and nobody had run properly.
   - The headline negative result is that the methods **disagree** — different genome representation, different mosaic-variant yield, different mutational profiles, and **limited concordance at the variant-caller level**.
   - The diagnosis matters more than the complaint: **read-level interrogation shows far more cross-method molecular support than caller-level overlap does**. The variants were there; the callers were throwing them away.
   - **RIVER** (Read-level Integration for Variant Evidence Recovery) operationalises this and expands the cross-method-supported candidate pool by **~two orders of magnitude** over caller overlap.
   - Critically they **validated it**: orthogonal sequencing at **~10,000×** across brain and peripheral tissues confirmed **roughly half** of tested RIVER-rescued candidates — a stated, unflattering, usable precision figure rather than a claim of recovery alone.
   - Recovered mosaic variants from a **single brain region** resolved both broadly distributed and regionally restricted clones and gave **lineage relationships among individual neurons**.
   - **Why it matters here:** the somatic-MPRA work depends entirely on the upstream somatic call set, and this says caller-level call sets are badly incomplete in exactly this tissue. If the ASD/SCZ somatic variant lists were built from caller output, a RIVER-style read-level pass could materially change what goes into the library — worth checking before the next design freeze.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.10.11.758380v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/13/2026.10.11.758380/F1.large.jpg)

6. **Gene-environment interaction loci with signatures of mid- to late Holocene selection show evidence for diet-dependent genetic effects** (first: Wijnhoven; senior: Dannemann; *bioRxiv*, 11 October 2026).
   - Challenges an assumption built into nearly every selection scan: that **a variant's effect is constant across environments**. If the effect is environment-dependent, so is the selection coefficient, and a constant-effect scan is mis-specified.
   - Method joins two datasets that are rarely combined — **biobank-scale genome-wide GxE maps** and **ancient-DNA allele-frequency trajectories over the last ~10,000 years** — turning "is this GxE locus adaptive?" into a direct temporal test.
   - Of **45 independent GxE loci**, **three show significant directional selection**, associated with **urate, LDL-C and cholesterol**.
   - The suggestive detail is the timing: the three show **parallel frequency increases with acceleration points clustering at ~4,700–7,200 years ago**, consistent with a shared environmental driver rather than three independent histories.
   - Selection-associated GxE loci were **enriched for urate-related variants and for interactions with meat and cheese consumption**, with a **consistent interaction direction** across loci — and more broadly, **GxE variants are enriched among GWAS loci carrying selection signatures**.
   - ⚠ Three significant loci out of 45 is a small set; the enrichment claims rest on more data than the individual trajectories do.
   - **Why it matters here:** `archaic-introgression` and the DeepSweep work both score selection under constant-effect assumptions. This is a concrete argument that some sweep signal is environment-conditional, and the dietary-transition timing overlaps the window our Oceania and Holocene analyses already care about.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.10.05.756704v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/11/2026.10.05.756704/F1.large.jpg)

---

## Week of 2026-10-11

1. **Systematic mapping of enhancers, silencers and topological elements with prime-editing deletion screens** (first: Cai; senior: Engreitz; *bioRxiv*, 9 October 2026).
   - **Swap-seq** couples **pooled twin prime editing** to flow sorting, so hundreds of endogenous regulatory sequences are *deleted* — not silenced, not moved into a reporter — and the quantitative effect on a nearby gene is read out directly.
   - The design point is **mechanistic class-agnosticism**: one assay scores enhancers, silencers and CTCF insulators in the same experiment, where CRISPRi conflates them and MPRA sees none of the topological ones.
   - Applied to the regulatory landscape of **PPIF in THP-1 monocytes**, quantifying distal and intronic enhancers and characterising CTCF insulators in the native locus.
   - The new biology is a **silencer acting through HDAC-mediated repression of neighbouring enhancers** — repression of the *elements*, not of the promoter. Hundreds of other loci share its chromatin signature and TF-binding profile, so the authors argue this is a class rather than a one-off.
   - The benchmark result is the one to carry forward: sequence-to-function models **capture local element activity but fail to link elements to their distal target genes**. Local activity is learnable from sequence; wiring, so far, is not.
   - **Why it matters here:** this is the cleanest external statement of the gap `mpac` sits in. Our MPRA scores intrinsic activity and the UKBB CRISPRi work scores element→gene effect; Swap-seq does both in one native-locus assay, and its silencer class is exactly the category an MPRA would call inactive and a CRISPRi screen would call a hit with the wrong sign. Worth deciding whether the lab wants a deletion-based arm alongside CRISPRi, and the model-benchmarking section is a direct test our own fine-tuned models should be run through.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.10.08.756856v1

   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/09/2026.10.08.756856/F1.large.jpg)
2. **Cerberus: bidirectional state-space blocks improve accuracy and efficiency of regulatory sequence models** (first: Kelley; senior: Linder; *bioRxiv*, 9 October 2026).
   - The framing argument is a data argument, not an architecture argument: **the reference genome caps the number of unique training sequences**, and new assays add labels rather than sequence. That asymmetry should favour architectures that extract more per sequence.
   - Controlled swap: Borzoi's **transformer blocks replaced with Hydra**, a bidirectional state-space block built on Mamba-2, with the rest of the architecture and the training data held fixed — so the comparison is about the long-range block itself.
   - Hydra blocks ran **5.7× faster on 8,192-token inputs** and improved both held-out coverage prediction and fine-mapped eQTL classification.
   - Linear cost in sequence length let them run at **32 bp resolution and delete the U-net decoder** — the resulting convolution-SSM model is **both smaller and more accurate** than what it replaced. Removing a component and gaining accuracy is the strongest form of this result.
   - Scaled up, **Cerberus** is an **ensemble of eight models over 786 kb of input**, beating Borzoi on **GTEx v11 fine-mapped eQTL, sQTL and paQTL** with negatives matched on allele frequency, gene expression and phenotype-specific positional annotation (**0.692 vs 0.668 mean eQTL AUPRC**).
   - The negative-matching deserves attention independently of the model: most published variant-effect AUPRCs are inflated by unmatched negatives, and this is a usable recipe for not doing that.
   - **Why it matters here:** Grace's AlphaGenome fine-tuning and `malinois-coda` both pay the attention tax at long context. A 5.7× cheaper long-range block at higher resolution changes what is affordable to fine-tune on MPRA data, and the matched-negative eQTL benchmark is a fairer scoreboard than the one we and others have been using.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.10.02.756377v1

   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/09/2026.10.02.756377/F1.large.jpg)
3. **High-throughput identification of chromatin-opening transcription factors** (first: Keith; senior: Domcke; *bioRxiv*, 9 October 2026).
   - Asks a question usually answered anecdotally: of **~1,600 mammalian TFs**, which ones, when newly expressed, actually **open closed chromatin** — and why only at some of their motif occurrences.
   - Method avoids the usual overexpression artefact: **pooled CRISPRa on endogenous TFs to physiological levels** in mouse ES cells, rather than transgenic blasting. 240 developmental TFs screened for transcriptional response, 60 taken forward.
   - Joint **gene expression + chromatin accessibility in ~140,000 single cells**, so opening and its transcriptional consequence are measured in the same nucleus.
   - Two mechanistic classes fall out. **Solo openers** (e.g. **Cdx2, Sox10**) create accessibility on their own, and do so **preferentially at distal sites closed in mESCs that become cell-type-specific enhancers later in development** — the factor anticipates the enhancer.
   - **Co-TF-dependent openers** need a partner: either by exploiting **pre-existing heterogeneity** in the mESC pool (↑Grhl1 only opens in Tfap2c+ cells, at dual-motif sites), or by **hierarchical activation** of a second factor. Same factor, different answer depending on what else is already on.
   - **Why it matters here:** this is the missing variable in cell-type-specific synthetic CRE design. `malinois-coda` and the R61/R33 synthetic-DAM-CRE work choose motifs for a target cell type; this says whether a motif is usable depends on whether its TF can open chromatin there and on which co-factors are co-expressed. The solo-opener list is a short, concrete shortlist of motifs worth over-weighting in designs intended to work from a closed start.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.10.07.757445v1

   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/09/2026.10.07.757445/F1.large.jpg)
4. **Expanding the DNA motif lexicon of the transcriptional regulatory code** (first: Fan; senior: Singh; *bioRxiv* v2, 10 October 2026).
   - Target is **composite elements (CEs)** — stereospecific arrangements of simple motifs that sharpen DNA–protein specificity and carry combinatorial logic. Known to matter, systematically under-catalogued.
   - Pairs genome-scale computational discovery (**CEseek**) with **custom MPRAs**, so a predicted CE is tested for activity rather than only for enrichment, with coincident/cooperative TF binding checked in vivo and in vitro.
   - **GRACE**, a deep model trained on the MPRA data at **single-nucleotide resolution**, learns the CE lexicon and then **predicts activities of variants and of stereospecific CE configurations that were never built** — the generalisation claim that makes the lexicon useful rather than descriptive.
   - Comparison against models trained on **chromatin accessibility** shows convergence on the same lexicon while separating **which motifs drive transcription from which drive accessibility** — two things routinely conflated in motif interpretation.
   - The stated application is **CE-aware interpretation of disease-associated non-coding variants**: a variant can be motif-neutral in isolation and still break a composite arrangement.
   - **Ryan Tewhey, Susan Kales and John Ray are co-authors**, so the MPRA design will be close to our own conventions and the data should be directly comparable.
   - **Why it matters here:** a trained, MPRA-grounded model of motif *syntax* is what our emVar interpretation currently lacks — we read hits against single-motif PWMs. Running `mpac` emVars through a CE lens is a cheap reanalysis with a real chance of explaining allelic skews that no single motif disruption accounts for.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.1101/2025.07.09.662874v2
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2025/07/15/2025.07.09.662874/F1.large.jpg)

5. **STEER-seq: a recombinase-based platform for pooled multimodal single-cell perturbation screening** (first: Migliori; senior: Bassett; *bioRxiv*, 9 October 2026).
   - The problem it fixes is one every lentiviral screen carries: **variable transgene copy number, integration site and genomic context** make quantitative comparison across perturbations unreliable.
   - **Bxb1-mediated irreversible integration at a defined safe-harbour locus**, promoterless donor libraries, barcode-tracked perturbations — **single copy, one promoter, one genomic context**, virus-free, in human iPSCs.
   - Biological proof: **SPI1 alone drove differentiation toward HSC/MPP-like progenitors with no exogenous cytokines**, and **transient** induction produced progenitors that kept multilineage potential — a dose/duration result that would be hard to trust with variable copy number.
   - **Joint RNA + chromatin accessibility** readout let them reconstruct perturbation-induced gene regulatory networks, including a **RUNX2-driven osteoblast programme**.
   - **Why it matters here:** directly relevant to the iPSC/NGN2 work in `#joint_jax_yale_ipsc` and `#ipscs`. Julio's note this week that **NGN2 lines are prone to differentiation and need extensive QC after sorting** is the same class of problem — landing-pad integration removes copy-number and position variance as a confounder, and is worth weighing against the current CRISPRi-machinery build for the cross-species lines.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.10.08.757551v1

   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/09/2026.10.08.757551/F1.large.jpg)
6. **Fine-tuning genomic models on rare splicing events identifies a biomarker of TDP-43 pathology** (first: Martin-Linares; senior: Ling; *bioRxiv*, 9 October 2026).
   - Tests a claim foundation models are usually granted rather than shown: that pretraining transfers to **rare, poorly annotated events**. The test case is **TDP-43 cryptic exons**, which are under-represented in standard annotation.
   - Head-to-head: **AlphaGenome** against **OpenSpliceAI**, a task-specific splice model. Fine-tuned OpenSpliceAI recovered held-out cryptic exons in human and mouse and captured **allele-specific splicing at the disease-associated UNC13A locus**.
   - The instructive failure: a prediction head on **AlphaGenome's frozen backbone failed outright**. Only **unfreezing and fine-tuning all weights** let it generalise — so the pretrained representation did not already contain the signal in a linearly readable form.
   - Applied genome-wide, the fine-tuned model found new cryptic splicing in **CLDN11** and **ARHGAP23**, both **validated in FTLD-TDP brain tissue**; the CLDN11 event is predicted to make a **neoepitope usable as an oligodendrocyte-specific biomarker**.
   - **Why it matters here:** a direct, cautionary data point for Grace's AlphaGenome→MPRA fine-tuning. Frozen-backbone probing is the cheap option and it failed here on a rare-event task; MPRA hits are also a rare, under-represented class relative to the pretraining distribution. The practical read: budget for full fine-tuning, and treat a weak frozen-feature baseline as uninformative about the model's ceiling rather than as evidence against it.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.10.07.757366v1

   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/09/2026.10.07.757366/F1.large.jpg)
---

## Week of 2026-10-04

1. **Single-allele nanoscale mapping of regulatory variants** (first: Hamley; senior: Davies; *Nature Genetics*, 2 October 2026).
   - Introduces **MCCv**, a Micro Capture-C variant-to-function platform that reads **chromatin structure one allele at a time**, so a heterozygote becomes its own internal control rather than two genotypes compared across samples.
   - Because reads are phased, MCCv links a cis-regulatory variant to **allelically imbalanced expression of its target gene** in the same cells — the step that usually requires a separate eQTL cohort.
   - Applied to **405 cis-regulatory elements** implicated in immune-mediated inflammatory disease in **CD4+ T cells**, i.e. a disease-relevant primary cell type, not a convenient line.
   - The headline mechanism is a **gain of function**: a risk allele **creates a neo-CTCF motif** that blocks super-enhancer contact with the *SESN3* promoter. Most non-coding mechanisms are framed as loss of binding; this is the inverse, and insulation rather than activation is the effector.
   - Downstream biology is closed out: **SESN3 senses tryptophan to regulate mTOR**, with mouse models supporting a role in autoimmunity.
   - They also **read out variant effects on contacts directly after genome editing**, making the assay a validation step as well as a discovery one.
   - **Why it matters here:** this is the structural complement to what MPRA measures. MPRA scores an element's intrinsic activity; MCCv asks whether the variant changes *which promoter that element talks to*. For `mpac` and the UKBB CRISPRi work, a variant that is MPRA-null but contact-altering is exactly the class we would currently miss — worth considering as an orthogonal follow-up assay on emVar-negative but CRISPRi-positive elements.
   Shared `#interesting_papers`.
   https://www.nature.com/articles/s41588-026-02776-8
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41588-026-02776-8/MediaObjects/41588_2026_2776_Fig1_HTML.png)

2. **Population-scale immune multiome atlas reveals regulatory disease mechanisms** (first: Kanai; senior: Xavier; *Nature*, 30 September 2026).
   - Paired **snATAC-seq + snRNA-seq on 10 million PBMCs from 1,108 Finnish individuals** — the point is that both modalities are measured *in the same nuclei at population scale*, so chromatin and expression effects can be chained rather than correlated across cohorts.
   - Yields **51,083 cis-eQTLs (20,829 genes), 338,100 cis-caQTLs (210,584 peaks), 119,094 putative causal variants and 593,765 peak–gene links**.
   - The central result is a **cascade argument**: variants that complete the chromatin→expression chain show **twice the disease colocalization** of variants with chromatin-only effects. Accessibility change alone is a weak predictor of phenotype; transmission to expression is what matters.
   - **MPRA validated 10,428 fine-mapped molecular QTLs** — one of the largest reporter-assay validation sets attached to a QTL study, and a strong external precedent for using MPRA as the arbiter rather than the discovery engine.
   - At **evolutionarily constrained genes** they find **regulatory buffering**: accessibility shifts are normal in size, but expression barely moves, because the gene is served by **more numerous, individually weaker enhancer–gene links**. Redundancy, not insensitivity.
   - **Why it matters here:** the buffering result reframes a problem the lab keeps hitting — why strong CRISPRi/accessibility hits so often fail to move expression. It predicts that constrained genes need *combinatorial* perturbation, which bears directly on the UKBB CRISPRi design and on how `mpac` should weight constraint. The 10,428 MPRA-validated QTLs are also an immediately usable external benchmark set.
   Shared `#immune_mpra`.
   https://www.nature.com/articles/s41586-026-11078-2
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41586-026-11078-2/MediaObjects/41586_2026_11078_Fig1_HTML.png)

3. **Massively parallel characterization of common genetic risk variants for mental health disorders in glutamatergic neurons** (first: Fischer; senior: Schulte; *European Neuropsychopharmacology*, October 2026).
   - MPRA of **psychiatric GWAS risk variants** (schizophrenia, bipolar disorder, ADHD, autism) assayed in **human iPSC-derived NGN2-induced glutamatergic neurons**.
   - The design choice worth noting is the cell state: NGN2 induction gives a reasonably homogeneous excitatory-neuron population quickly, trading developmental fidelity for scale and reproducibility in a variant screen.
   - Framing is the standard one for this field — thousands of associated variants, overwhelmingly non-coding, with unresolved function — but the assay is being applied to a cell type where psychiatric heritability is actually enriched.
   - ⚠ This is a **conference abstract** (ECNP, vol. 111:113125), not a full paper — numbers of variants tested, hit rates and validation are not yet public, and no figure exists. Treat as a signal of what is coming rather than a result to cite.
   - **Why it matters here:** closest external neighbour to `brain-celltype-mpra` and to the MIND Prize framing, and Steve flagged it in channel as data the lab would want. Worth tracking to the full preprint and, if the data become available, benchmarking against our own neuronal MPRA hits.
   Shared `#interesting_papers`.
   https://doi.org/10.1016/j.euroneuro.2026.113125

4. **Scalable saturation mutagenesis reveals gene regulatory architecture and rare variant effects** (first: Yuan; senior: Kelley; *bioRxiv*, 30 September 2026).
   - **Multi-ISM** reframes in-silico saturation mutagenesis as a **sparse recovery problem**: instead of scoring one mutation per forward pass, it mutates many positions at once and deconvolves the individual contributions.
   - The efficiency claim is the whole point — **~45× fewer model evaluations** than exhaustive single-variant ISM, while **matching or exceeding** its accuracy on variant-effect benchmarks. Exhaustive ISM costs millions of passes per gene and billions-to-trillions genome-wide, which is why nobody runs it at scale.
   - **Architecture-agnostic**: it transfers across long-context sequence-to-function models rather than being tuned to one (relevant given how fast the Enformer→Borzoi→AlphaGenome lineage is moving).
   - Applied to **5,000 protein-coding genes including 3,317 OMIM disease genes**, producing **base-pair-resolution, tissue-resolved attribution maps over 500-kb windows** that supported enhancer–gene prioritization and cell-type-specific element calls.
   - A clean negative-control-style finding: **more constrained genes had smaller predicted mutational effects** — which is either real buffering (cf. the Kanai atlas above) or a model artifact, and the paper does not fully separate those.
   - Aggregating predictions into **gene-level rare-variant burdens** improved personalized expression prediction over a common-variant elastic net, **with the largest gains at expression outliers**.
   - **Why it matters here:** Grace's AlphaGenome→MPRA fine-tuning and `malinois-coda` both live downstream of "how do we interrogate a trained CRE model cheaply enough to be useful". Multi-ISM is a drop-in that would make saturation-style interpretation of our own fine-tuned models routine rather than a one-off compute project. Caveat: everything here is *in silico* — no reporter data anywhere in the paper.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.09.30.755794v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/01/2026.09.30.755794/F1.large.jpg)

5. **Phenotypes of ultra-rare variant carriers benchmark variant effect scores** (first: Londhe; senior: Gagneur; *bioRxiv*, 1 October 2026).
   - **UKBBGym** benchmarks coding and non-coding variant scores against **plasma protein abundance and quantitative traits in UK Biobank carriers of ultra-rare variants** — a phenotype-grounded ground truth rather than clinical pathogenicity labels.
   - The methodological argument is about **what the benchmark is free of**: no ascertainment bias from curated clinical labels, no physiological mismatch from a cell-line assay, and no confounding from common-variant associations. Ultra-rare carriers give near-independent observations.
   - Headline result, and an uncomfortable one for this field: **scores built for coding and splicing variants correlate more strongly with protein abundance and quantitative traits than scores modelling transcriptional regulation**.
   - Second uncomfortable result: **experimental assays do not consistently beat computational scores** for missense effects — relevant to how much weight an MPRA-style readout should carry as "validation".
   - Comparing **captured versus detectable variance** shows substantial headroom, concentrated in **indels and loss-of-function variants**.
   - For coding variants the benchmark is **reproducible from public summary statistics**, which matters for whether anyone outside UKBB access can actually use it.
   - **Why it matters here:** this is a benchmark `mpac` will eventually be scored on, and the regulatory-scores-underperform finding is the kind of result worth engaging with directly rather than around. Note the likely confound: plasma protein abundance is a readout biased toward coding and splicing mechanisms, so the comparison may be structurally unfair to regulatory predictors — which is itself an argument the lab is well placed to make. Hilary Finucane is a co-author, and a Siraj et al. co-author.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.10.01.755962v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/10/02/2026.10.01.755962/F1.large.jpg)

6. **Pangenome-resolved polymorphic transposable elements reveal human regulatory evolution in action** (first: Jiang; senior: Wang; *bioRxiv*, 24 September 2026).
   - Nearly everything known about TE-derived regulatory function comes from **ancient, already-fixed insertions** — the survivors, scored long after selection finished. This paper goes after the **polymorphic phase**, before fixation or loss.
   - The enabling resource is **231 haplotype-resolved human pangenomes with matched long-read multi-omics**, which lets segregating TE alleles be resolved **as sequences, as epigenetic states, and as transcript components** rather than scored present/absent.
   - Origins of these alleles **extend beyond recent transposition** — so the polymorphic pool is not simply "new insertions".
   - Regulatory consequences **depend on methylation state and transcript context**, and are **often missed by gene-level analyses** — a direct warning about the resolution at which TE effects are usually tested.
   - The evolutionary claim: selection **favours element presence and absence alike**, so regulatory innovation before fixation is **a mixture of gain, remodeling and loss**, not one-way accumulation.
   - **Why it matters here:** directly adjacent to `archaic-introgression` and the 3′UTR evolution work, and it supplies the segregating-TE allele set that an MPRA could test functionally — the obvious missing experiment in this paper is a reporter assay, which is what this lab does. Also relevant to the Matoba/Stein Alu result digested last week: two independent routes to "transposable elements are an active source of segregating regulatory variation".
   Shared `#interesting_papers`.
   https://www.biorxiv.org/content/10.64898/2026.09.24.754167v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/09/30/2026.09.24.754167/F1.large.jpg)

7. **Denisovan introgression left differential selection regimes in Humans and Neanderthals on the SLC30A9 gene** (first: Garcia-Calleja; senior: Bosch; *bioRxiv*, 23 September 2026).
   - Revisits a long-standing adaptive-introgression candidate: **rs1047626**, a highly differentiated non-synonymous variant in the zinc transporter *SLC30A9*, whose selected haplotype in out-of-Africa populations closely resembles the Denisovan sequence.
   - The ambiguity it attacks is one the lab knows well — **archaic introgression versus retained ancient human variation**, and if archaic, **which archaic source**. Haplotype similarity alone cannot separate these.
   - Method: **forward-in-time simulations of competing demographic scenarios, scored by Approximate Bayesian Computation coupled to machine learning** — a likelihood-free route to model choice where no tractable likelihood exists.
   - The inferred history is non-obvious: a **Denisovan origin** for the allele, but introgressing **into Neanderthals first**, and reaching non-African modern humans **via Neanderthals** rather than directly.
   - Derived-allele frequencies across **African populations are consistent with back-to-Africa migration**, rather than requiring independent origin.
   - Selection is **strong in East Asian and other out-of-Africa populations**, but the inferred coefficient in Neanderthals is much weaker — the same allele under different regimes in different hosts.
   - **Why it matters here:** a clean methodological template for `archaic-introgression` and `deepsweep2` — ABC-plus-ML for discriminating introgression scenarios is exactly the kind of model-choice problem the sim-vs-empirical harmonization work keeps running into. Note the limit: this is entirely inference from sequence, with **no functional assay** of the variant, which is the gap an MPRA fills.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.09.23.753770v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/09/28/2026.09.23.753770/F1.large.jpg)

8. **Function-preserving watermarking of AI-generated proteins** (first: Stutz; senior: Kohli; *Nature*, 30 September 2026).
   - **SynthIDBio** embeds a detectable watermark into AI-generated protein **sequences** and **structures**, to establish provenance as generative design tools proliferate.
   - The non-trivial constraint is **function preservation**: watermarked designed protein binders retained **binding affinity comparable to non-watermarked counterparts**, with near-perfect watermark detection.
   - **SynthIDBio-structure** is a **fine-tuned AlphaFold3** model that embeds an imperceptible watermark into predicted biomolecular structures — watermarking the *prediction*, not only the design.
   - Explicitly framed as proof-of-concept, motivated by **biosecurity and information-veracity** concerns rather than a current deployment.
   - **Why it matters here:** off the usual watch-topics, but it sits on the question of provenance for *designed sequence* generally. The lab designs synthetic CREs with generative models (`locium-synthetic-promoters`, `malinois-coda`); if provenance norms arrive for proteins they will arrive for regulatory DNA too, and a watermark that must survive without perturbing measured activity is a strictly harder problem for a CRE than for a binder.
   Shared `#interesting_papers`.
   https://www.nature.com/articles/s41586-026-10965-y
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41586-026-10965-y/MediaObjects/41586_2026_10965_Fig1_HTML.png)

---

## Week of 2026-09-27

1. **The gene-regulatory evolution of the human skeleton** (first: Yan; senior: Gokhman; *Nature*, 23 September 2026).
   - An MPRA screen of **561,410 human-derived substitutions** in regulatory elements, identifying **15,077 with human-specific activity** — a scale that makes this the reference dataset for human-derived regulatory change, not a candidate-locus study.
   - Paired with **human–ape hybrid cells**, which control for trans background and isolate cis effects; these showed **widespread downregulation of glycosaminoglycan (GAG) biosynthesis genes**.
   - The molecular signal is corroborated at the tissue level: human cartilage shows a **three- to fourfold reduction in joint GAG content** versus non-human apes, consistent **across eight joint types** — a rare case of MPRA output matching a measured physiological phenotype.
   - The GAG pathway carries **signatures of selection**, concentrated in chondroitin sulfate biosynthesis, and the ***ACAN* GAG anchor repeats expanded uniquely in humans in two pulses** — two independent lines of evidence that this was selected, not drift.
   - The framing is a trade-off: reduced GAG aligns with human-specific skeletal morphology **and** with elevated susceptibility to degenerative joint disease such as osteoarthritis.
   - **Why it matters here:** this is the closest external analogue to the lab's own archaic/modern 3′UTR work — same logic (assay human-derived regulatory variants at scale, then find the pathway), but on coding-adjacent skeletal biology, and it demonstrates the hybrid-cell cis/trans control as a complement to MPRA. Directly relevant to `archaic-3utr-mpra` and a useful precedent for how to land a human-specific-regulation story in a general journal.
   Shared `#interesting_papers`.
   https://www.nature.com/articles/s41586-026-11053-x
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41586-026-11053-x/MediaObjects/41586_2026_11053_Fig1_HTML.png)

2. **Massively parallel assessment of gene regulatory activity at human cortical-structure-associated variants** (first: Matoba; senior: Stein; *Nature Neuroscience*, 23 September 2026).
   - MPRA over **9,092 cortical-structure-associated variants in human neural progenitor cells** — the relevant cell state for cortical surface area, rather than a convenient immortalized line.
   - **918 variants across 150 loci showed regulatory activity (76% of loci tested)**, and **more than half showed allelic effects** — a high hit rate that argues the GWAS signal for brain structure is substantially regulatory.
   - The mechanistic surprise: **Alu elements drove most of the activity**, specifically **younger Alus retaining intact RNA Pol III A/B box promoter elements** — a transposable-element origin for cortical regulatory variation.
   - **Wnt stimulation changed regulatory activity at a subset of loci**, i.e. condition-dependent enhancers that a single-condition MPRA would score as inert — a direct argument for assaying perturbed states.
   - Regional specificity was explained by **transcription-factor expression**: variants disrupting a TF's binding site had stronger effects in brain regions expressing that TF more highly.
   - **CRISPRi validation at the *FOXO3* locus** tied the regulatory effect to cortical surface area, closing the loop from reporter to phenotype.
   - **Why it matters here:** this is `brain-celltype-mpra`'s nearest neighbour and a template for the MIND Prize logic — measure a cell state, find the state-dependent elements. The Wnt-dependence result in particular supports assaying **resting vs activated** states rather than one condition, which is exactly the homeostatic-vs-DAM design.
   Shared `#interesting_papers`.
   https://www.nature.com/articles/s41593-026-02454-2
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41593-026-02454-2/MediaObjects/41593_2026_2454_Fig1_HTML.png)

3. **Mapping and rewiring the MYBPC3 promoter for rescue of haploinsufficiency driven hypertrophic cardiomyopathy** (first: Renberg; senior: Helms; *bioRxiv*, 22 September 2026).
   - **Saturation mutagenesis MPRA in human iPSC-derived cardiomyocytes** across the *MYBPC3* promoter, mapping the essential regulatory elements and the noncoding loss-of-function variants within them.
   - The therapeutic inversion is the interesting part: rather than correcting the mutant allele, they **engineer the promoter to raise expression of the remaining wild-type allele** — treating haploinsufficiency as a dosage problem solvable in *cis*.
   - Screening **thousands of sequence and TF-binding-site combinations** identified **synergistic edits** that robustly increase expression, i.e. the gains were combinatorial rather than additive single-site effects.
   - Presented as a **generalizable strategy for haploinsufficient disease**, not a one-locus result.
   - **Why it matters here:** this is promoter *engineering as therapy* with a Kundaje/Engreitz/Kitzman methods stack — the same design space as `locium-synthetic-promoters` and the MIND Prize Aim 1, but tuning a natural promoter instead of writing one de novo. The synergy finding is a caution for any additive model of designed elements.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.09.20.752987v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/09/22/2026.09.20.752987/F1.large.jpg)

4. **A single-nucleus multi-omic atlas of gene regulation across 21 adult human tissues** (first: Fan; senior: Ardlie; *bioRxiv*, 27 September 2026).
   - Joint transcriptome + chromatin accessibility on **459,856 single-nucleus profiles, 21 tissues, 4 donors**, resolved into **9 lineages, 61 broad cell types and 313 subclusters**.
   - Catalogues **>1 million candidate cis-regulatory elements, of which 161,270 were previously unidentified** — the incremental discovery is concentrated in cell types that bulk and single-modality atlases under-sample.
   - Links elements to genes with **871,177 cCRE–gene associations**, and uses these to **train predictive models of variant effect** — the atlas is built as model training data, not just a browser resource.
   - From the GTEx group, so tissue sampling and donor metadata are aligned with existing GTEx eQTL resources.
   - **Why it matters here:** a ready-made, cell-type-resolved training and evaluation substrate for `mpac` and for cross-species ATAC modelling — and the cCRE–gene links are the kind of ground truth that MPAC-style predictions are scored against. Worth checking the microglia/brain subclusters against the MIND Prize plan.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.09.25.754561v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/09/26/2026.09.25.754561/F1.large.jpg)

5. **Genetic background shapes AI-predicted variant effects** (first: Schilder; senior: Koo; *bioRxiv*, 7 April 2026).
   - Introduces **pVEP (personalized variant effect predictor)** and asks a question most benchmarks skip: does the *same* variant get the *same* prediction on a different haplotype background?
   - Scale: ~**85,000 missense, splice-altering and UTR variants** evaluated across **3,891 human genomes** and millions of haplotypes, using deep-learning effect predictors.
   - The headline result is a reproducibility problem for variant annotation: **many clinical variants are predicted pathogenic on some genetic backgrounds and benign on others** — the prediction is a property of the haplotype, not the variant.
   - Mechanisms are named rather than left as noise: **shifts in protein contacts** and **changes in splice-site recognition** account for much of the background dependence.
   - The equity consequence is explicit — background-dependent annotation matters most for **genetically diverse populations**, who are furthest from the reference haplotype the models were tuned on.
   - **Why it matters here:** the protein-coding mirror of last week's Kreevan/Org non-additivity result, and the same warning for `mpac` and for ClinVar VUS work — a model scored on reference + single alternate allele is answering a narrower question than the clinical one. Note this is an **April preprint** surfaced by the lab this week, not a new posting.
   Shared `#interesting_papers`.
   https://www.biorxiv.org/content/10.64898/2026.04.04.715328v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/04/07/2026.04.04.715328/F1.large.jpg)

6. **Autism genes converge on three functional programs organized by neuronal subclass, developmental timing, and cortical patterning** (first: Smith; senior: Gandal; *bioRxiv*, 24 September 2026).
   - Takes **253 autism-associated genes** and asks where in neurodevelopment they actually act, rather than stopping at the gene list.
   - Genetic burden **concentrates in temporally-resolved neuronal subclasses** — newborn excitatory neurons, immature interneurons, and maturing intratelencephalic lineages — so the signal is a developmental *window*, not a cell type alone.
   - Convergence onto **three programs**: gene regulation, neuronal morphogenesis, and synaptic transmembrane signalling, with **MEF2C, SOX11 and FOXP2** as regulatory hubs.
   - Risk genes show an **anterior-to-posterior cortical expression gradient anchored in visual cortex**, and clinical severity tracks the pattern of excitatory-neuron involvement.
   - **Why it matters here:** the gene-regulation program is the entry point for MPRA/CODA work in neural cell types, and the named TF hubs are concrete motif targets. Also directly adjacent to the somatic-mosaicism/ASD strand of the K99.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.09.22.753508v2
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/09/23/2026.09.22.753508/F1.large.jpg)

7. **Targeted single-nucleus sequencing of 39,800 neurons reveals extensive low-frequency somatic variants** (first: Bidhan; senior: Rademakers; *bioRxiv*, 23 September 2026).
   - **Single-nucleus amplicon sequencing of 39,800 neurons** from superior temporal gyrus, FTLD-TDP type C versus controls — depth chosen to reach mutation frequencies bulk sequencing cannot see.
   - Finds an extensive landscape of **ultra-low-frequency (<1%) somatic mutations** across FTLD-TDP-associated genes, with ***TARDBP* carrying the highest proportion of mutation-bearing neurons**.
   - Two counterintuitive observations drive the interpretation: somatic burden **decreased with age at death**, and the **C-terminal domain showed *lower* mutational frequency than other regions** despite being the disease-relevant domain.
   - The authors' resolution is selective loss — **neurons carrying damaging mutations are progressively lost before autopsy**, so what survives to be sequenced is a depleted, biased sample. That reframes any cross-sectional somatic-burden estimate in post-mortem brain.
   - **Why it matters here:** methodologically the closest published analogue to the somatic-mosaicism arm of the K99, and the survivorship-bias argument is one the K99 will need to address directly in its own design.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.09.21.753260v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/09/23/2026.09.21.753260/F1.large.jpg)

8. **Reference genomes and fossils revise bat family phylogeny and biogeography** (first: Morales; senior: Teeling; *Nature*, 23 September 2026).
   - **Chromosome-level long-read assemblies for 103 bat species, 42 of them new, covering all 21 bat families** — the assembly-quality jump is what lets the phylogeny be revised rather than re-litigated.
   - Resolves contested relationships: **Myzopodidae as the earliest branch within Vespertilionoidea**, and **Emballonuroidea and Vespertilionoidea as sister groups**; reconstructs **26 ancestral bat chromosomes**.
   - Explains *why* earlier studies disagreed — a **mosaic evolutionary history** across the genome, meaning single-locus or low-coverage approaches were sampling conflicting histories.
   - Integrating **699 morphological characters across 65 species including 44 pre-Quaternary fossils** with neutrally evolving genomic sites, fossilized birth–death and dispersal–extinction analyses place **bat origins — and thus powered flight — in Europe in the late Palaeocene**, refuting African and North American origins.
   - **Why it matters here:** shared in the Longevity Consortium channel as a consortium output. Beyond the phylogeny, this is a substantially upgraded comparative substrate for cross-species regulatory modelling — the kind of alignment backbone `#atac_prediction` and the Zoonomia-style work depend on, in a clade central to the longevity portfolio. **Not a Reilly-lab paper** — Reilly is not an author.
   Shared `#longevity-consortium_p2_internal`.
   https://www.nature.com/articles/s41586-026-11007-3
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41586-026-11007-3/MediaObjects/41586_2026_11007_Fig1_HTML.png)

---

## Week of 2026-09-20

1. **Massively parallel characterization reveals context-dependent and non-additive regulatory effects of closely spaced variant pairs** (first: Kreevan; senior: Org; *bioRxiv*, 11 September 2026).
   - An MPRA over **7,285 pairs of close-proximity SNVs** drawn from blood-specific and broadly active enhancers, with **all four haplotypes** of each pair assayed in K562 — the design that actually isolates joint effects rather than inferring them.
   - Pairs were enriched for function by requiring **at least one member to be an eQTLGen eQTL**, so this is not a random-variant survey.
   - **57% of pairs had at least one derived haplotype differing significantly from the ancestral haplotype**, and individual variant effects frequently **flipped sign depending on the neighbouring allele** — allelic background, not the variant alone, sets the effect.
   - In a high-confidence subset, **59% (105/178) of pairs were non-additive**, and **non-additive pairs sat closer together than additive ones** — a distance dependence, which is the mechanistic tell.
   - The dominant deviation is **sub-additive**: when both single-derived haplotypes raised activity, the double-derived haplotype came in **below the additive expectation**, consistent with saturation/redundancy rather than cooperativity.
   - **Why it matters here:** this is the empirical counterpart to the exact reviewer question live on MPAC this week (R1C9 — haplotypes with empirical activity but near-zero prediction). It supplies external evidence that non-additivity is common, distance-dependent and largely sub-additive, which is precisely the regime a model trained on reference + single-variant alternates cannot represent. Also a ready-made benchmark for haplotype-level variant-effect prediction.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.09.10.750584v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/09/11/2026.09.10.750584/F1.large.jpg)

2. **Estimating cis and trans contributions to differences in gene regulation** (first: Hallgrímsdóttir; senior: Pachter; *GENETICS*, 11 September 2026).
   - A statistical framework for splitting an expression difference between two strains or species into a **cis component (local, allele-linked)** and a **trans component (diffusible, acting on both alleles)**.
   - The identifying logic is the classic F1-hybrid contrast: **allele-specific expression in the hybrid isolates cis**, and the difference between the parental ratio and the hybrid ratio gives trans — this work is about estimating that decomposition properly rather than by ad-hoc ratios.
   - Demonstrated across **yeast, human–chimpanzee hybrid cells, and mouse datasets**, with the claim that it **outperforms the prior analyses of those same datasets** — i.e. the re-analysis changes conclusions, not just error bars.
   - **Why it matters here:** the cis/trans split is the hinge of cross-species regulatory work — an MPRA measures cis by construction, so knowing how much of a between-species expression difference is cis at all bounds what a reporter assay can ever explain. Directly relevant to the xspecies-modeling thread and to interpreting human–chimp regulatory divergence.
   - ⚠ VERIFY: advance-access article; metadata taken from Crossref (the OUP page is bot-gated), and no figure could be retrieved.
   Shared `#interesting_papers`.
   https://academic.oup.com/genetics/advance-article/doi/10.1093/genetics/iyag228/8790449

3. **Using sequence-to-function models to interpret archaic hominin introgression** (first: Comerford; senior: Gallego Romero; *bioRxiv*, 01 September 2026).
   - Applies **AlphaGenome to 144,139 introgressed SNPs** segregating in present-day Papuan-ancestry individuals — a population whose introgressed variation is badly under-represented in reference resources, which is the gap the paper is built around.
   - The headline result is a **split verdict**: **chromatin-accessibility predictions recapitulate experimentally observed effects, while gene-expression predictions perform no better than chance**.
   - Sharper still, predictions **correlate better with a reporter assay of single-variant activity than with the same variants' effects in live cells** — the model is capturing *regulatory potential* of a sequence, not its realized effect in native chromatin.
   - Tissue-specific predictions let them nominate affected tissues for introgressed haplotypes, and they flag **JAK1 and TAB2** as genes under haplotypes carrying an excess of high-impact accessibility variants.
   - The authors are explicit about the limits: **variant→target-gene assignment and expression prediction remain unsolved** for introgressed variation.
   - **Why it matters here:** a direct, sober benchmark of a frontier sequence-to-function model on the lab's own archaic-introgression problem — and the finding that predictions track MPRA-style episomal activity better than in-cell effects is an argument *for* the reporter-assay-grounded approach, not against it.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.08.31.748430v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/09/01/2026.08.31.748430/F1.large.jpg)

4. **Identifying human-specific transcription factor binding site gains and losses that contribute to human-specific phenotypes** (first: Ferrando-Bernal; senior: Capra; *bioRxiv*, 12 September 2026).
   - Predicts **TFBS gains and losses for 16,883 modern-human-specific high-frequency variants** — the variants fixed or near-fixed in humans but ancestral in Neanderthal, Denisovan and great apes.
   - Intersecting with experimentally annotated **cCREs yields 3,357 human-specific variants that alter a motif**, the tractable subset of an otherwise uninterpretable catalogue.
   - The prioritization move is the interesting one: keep variants where **the target gene and the disrupted transcription factor are independently associated with the same phenotype** — a convergence filter rather than a score threshold.
   - That yields **128 candidate regulatory variants across 155 genes and 58 skeletal traits** known to differ between modern humans and archaic hominins, where the fossil record supplies an independent check.
   - Enrichment analyses extend the signal to **tissues with no fossil record — brain, vocal cords, testes and other reproductive organs**.
   - Independent support: the candidates are **enriched in modern-human-derived differentially methylated regions and among variants shown to alter expression in MPRAs**.
   - **Why it matters here:** a curated, motif-mechanistic shortlist of human-specific regulatory variants with MPRA-based validation already partly in hand — an obvious library input, and a complement to the hCONDEL line of work that asks the same question from deletions rather than substitutions.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.09.06.747930v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/09/12/2026.09.06.747930/F1.large.jpg)

5. **A massively parallel synthetic gene atlas for learning compact cis-regulatory grammar across cellular contexts** (first: Hagen; senior: Goodarzi; *bioRxiv*, 14 September 2026).
   - A company (Therna) platform release — **"Chronos"** — measuring **~60,000 compact cis-regulatory elements across ~50 cell lines in one pooled experiment**, split into a 5'UTR/internal-promoter module and a 3'UTR stability module.
   - The framing is deliberate: virtual-cell models learn cis regulation only from **endogenous genes inside broad native contexts**; synthetic genes with a **short, defined variable region** give a cleaner read of the code.
   - Two delivery arms separate two layers of control — **episomal DNA delivery gives DNA-normalized mRNA output (transcriptional)**, while **direct delivery of N1-methylpseudouridine-modified mRNA with longitudinal sampling gives decay rates (post-transcriptional)**.
   - Resolving 30,000-element libraries required **pushing single-cell RNA-seq to single-molecule quantification** — the scaling constraint worth noting for any sc-MPRA design.
   - **Why it matters here:** the same measurement problem scMPRAforge models, at a scale and with a cross-cell-line design worth benchmarking against; and the "compact element" emphasis lines up with the current push in `#generomics` toward shorter, cargo-friendly synthetic CREs. ⚠ VERIFY: an industry preprint and platform announcement — read the claims with that in mind.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.09.13.751267v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/09/14/2026.09.13.751267/F1.large.jpg)

6. **An atlas of transcription factor cooperation reveals how motif readers shape regulatory output** (first: Xiong; senior: Wang; *bioRxiv*, 18 September 2026).
   - Analyzes **1,552 TF binding datasets across 10 cell types**, testing competing mechanistic explanations for each TF–motif dependency against multi-omic data rather than assuming the canonical assignment.
   - The dependencies resolve into **three routes: direct sequence recognition, protein-mediated recruitment or exclusion, and regulatory context**.
   - The load-bearing result: a motif's predictive power was attributable to its **"canonical" TF in only about one third of resolved cases**, and those canonical TFs were often **barely expressed** in the cell type where the motif mattered.
   - **Motif similarity tracked regulatory-region type but not transcriptional outcome**; **reader identity tracked both** — so the protein interpreting the motif, not the motif label, predicts what happens.
   - Perturbation checks back this up: knocking down an inferred reader **dropped target-TF occupancy in proportion to the reader's prior binding**, and a natural variant disrupting the predictive motif propagated through every step of the inferred mechanism.
   - **Why it matters here:** motif-based interpretation of MPRA and model attributions routinely names the canonical TF; this says that attribution is wrong roughly two thirds of the time. A caution for how we read Malinois/MPAC motif explanations, and a reason to condition motif calls on cell-type TF expression.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.09.14.751590v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/09/18/2026.09.14.751590/F1.large.jpg)

7. **Identifying putative pathogenic non-coding variants in unresolved rare disease patients using topologically associated domains** (first: Gacita; senior: Grant; *bioRxiv*, 20 September 2026).
   - Targets the diagnostic gap directly: **at least 50% of rare-disease patients remain unresolved after exome/genome sequencing**, and a share of the missing diagnoses are non-coding variants that WGS detects but nobody interprets.
   - **GAVURD** takes **trio WGS alignments**, calls de novo and rare inherited variants, then **links each variant to disease genes via TAD membership** rather than nearest-gene, and ranks by phenotypic overlap with the proband.
   - Proof of concept on **ten unresolved probands implicated six potentially causal non-coding variants**, each on a confluence of evidence rather than a single score.
   - The honest limit is that TAD-based gene assignment is coarse — it bounds the search space but does not establish the element–gene link, which is where functional follow-up has to come in.
   - **Why it matters here:** this is the upstream half of the GREGoRi U01 logic — a systematic shortlist generator whose output is exactly what an MPRA or CRISPRi follow-up should be pointed at. Worth reading alongside the AlphaGenome-Atlas rare-disease use case from two weeks ago, which solves the same problem with a model rather than with topology.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.09.17.752339v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/09/20/2026.09.17.752339/F1.large.jpg)

---

## Week of 2026-09-13

1. **Predicting genome-wide functional constraints with GPN-Star** (first: Ye; senior: Song; *Nature*, 09 September 2026).
   - **A genomic language model with phylogeny built into the architecture** — GPN-Star conditions on whole-genome **alignments plus the species tree**, instead of asking a large transformer to rediscover evolutionary relatedness from raw sequence.
   - Trained separately at **vertebrate, mammal and primate timescales**, and the comparison is the interesting part: **which timescale wins is task-dependent**, with deeper evolution favouring some constraint tasks and recent divergence favouring others.
   - **State of the art across coding and non-coding variant effect prediction**, beating both standard gLMs and classical evolutionary models — the failure mode the authors call out for NLP-derived gLMs is that they are big and expensive yet still lose to phyloP-class methods.
   - Downstream genetics gains are concrete: **better prioritization of pathogenic and fine-mapped GWAS variants, stronger complex-trait heritability enrichments, and more power in rare-variant association testing**.
   - Generalizes beyond humans — trained for **mouse, chicken, *Drosophila*, *C. elegans* and *Arabidopsis***, arguing the framework rides the growth of comparative genomics rather than model scale.
   - **Why it matters here:** a conservation-native prior that is directly comparable to MPAC and Malinois-class sequence-to-function models, and Erin is already using it. The timescale decomposition is the piece worth stealing — it is the same question the archaic-introgression work asks about **when** constraint was imposed.
   Shared `#interesting_papers`.
   https://www.nature.com/articles/s41586-026-11005-5
   ![fig](https://media.springernature.com/lw685/springer-static/image/art%3A10.1038%2Fs41586-026-11005-5/MediaObjects/41586_2026_11005_Fig1_HTML.png)

2. **3D epigenome of glial cell types in developing human cortex** (first: Jones; senior: Shen; *Nature*, 02 September 2026).
   - Profiles **four glial populations from mid-gestation human neocortex** — ventricular radial glia, outer radial glia, OPCs and microglia — integrating **expression, accessibility, DNA methylation and 3D chromatin contacts**.
   - The logic is that **looping, not linear proximity, assigns a cCRE to its gene**: cell-type-specific contacts are what let them call cell-type-specific candidate cis-regulatory elements at all.
   - **cCREs were validated in transgenic mouse embryos**, so this is not a correlative atlas — the regulatory calls carry in-vivo evidence.
   - Machine learning prioritized **112 schizophrenia risk variants inside glial cCREs**, and the **rs4449074 risk allele was confirmed in vivo to disrupt a vRG enhancer** — a clean variant→element→cell-type→disease chain.
   - **oRG cCREs are enriched for human accelerated regions**, and a subset of those HARs show **activity differences from their chimpanzee orthologues**, contacting genes in neuronal development.
   - **Why it matters here:** this is the brain-cell-type regulatory map the brain-celltype-MPRA project is aimed at, and the HAR/chimp-ortholog comparison is exactly the human-specific-regulation axis the lab's evolution work runs on. Also a benchmark set of validated cell-type cCREs to test MPRA designs against.
   Shared `#interesting_papers`.
   https://www.nature.com/articles/s41586-026-10987-6
   ![fig](https://media.springernature.com/lw685/springer-static/image/art%3A10.1038%2Fs41586-026-10987-6/MediaObjects/41586_2026_10987_Fig1_HTML.png)

3. **AlphaGenome Atlas: a predictive map of every possible DNA letter change in the human genome** (first: Cheng; senior: Avsec; *Google DeepMind — resource release + technical report*, 08 September 2026).
   - **Precomputed AlphaGenome predictions for all ~9 billion possible single-nucleotide variants** in the human genome — roughly **27,000 prediction values per variant**, ~1 petabyte, free for academic use via a portal and the API.
   - Ships a single summary number, the **AlphaGenome Variant Impact (AVI) score**, which fuses AlphaGenome's regulatory predictions with **AlphaMissense**'s protein-level score so coding and non-coding variants are **ranked on one scale**.
   - AVI is **decomposed into additive feature attributions** — accessibility, splicing, conservation — so a score comes with a mechanism rather than a bare number.
   - Also releases a compendium of **>2,500 de novo sequence motifs** with genomic locations, usable for TF-binding interpretation of non-coding variants.
   - Early external uses: **GREGoR** investigators prioritized an overlooked *DNM1* splice-creating variant in unsolved rare disease; a UK Biobank reanalysis of **54,000 whole genomes found 22% more non-coding associations** by grouping rare variants on predicted molecular effect.
   - **Why it matters here:** a free, genome-wide baseline that every variant-effect claim will now be compared against — relevant to MPAC benchmarking and to the GREGoRi U01, whose consortium is already named as a user. ⚠ VERIFY: authorship is taken from the contributor list on the release page (Jun Cheng listed first, Žiga Avsec last); there is no conventional journal byline yet.
   Shared `#interesting_papers`.
   https://deepmind.google/blog/alphagenome-atlas-a-predictive-map-of-every-possible-dna-letter-change-in-the-human-genome/
   ![fig](https://lh3.googleusercontent.com/vOjFcTcdX2GCEB9yk-tJ7GAfyhTAMo-zW7scq3TrT9qk1mYw5qE0BdUqI8XQclMuUchZr7pYUFdVt3ZzrXc1NGFFJOqi7kIUX_QuAXZR7lkVzxjk=w1200-h630-n-nu-rw)

4. **Insights into longevity and virus-driven adaptation from *Myotis* bat genomes** (first: Vazquez; senior: Sudmant; *Nature*, 26 August 2026).
   - **Near-complete genome assemblies plus cell lines for eight closely related *Myotis* species** — the tight phylogenetic spacing is what makes selection scans interpretable here.
   - The central claim is a **link between longevity and antiviral immunity through pleiotropy**, rather than two independent bat superpowers.
   - **Different virus classes leave different signatures**: genome-wide over-representation of **positive selection in DNA-virus-interacting proteins**, but elevated **copy-number variation for RNA-virus-interacting proteins**.
   - ***Myotis*-specific duplications of *EIF2AK2*/PKR** carry **ancient trans-species copy-number polymorphisms** — variation maintained across speciation events, a strong signal of long-term balancing pressure.
   - **Recurrent evolution of long lifespan tracks positive selection in cancer pathways**, backed by a distinct DNA-damage response in primary cells of the long-lived *M. lucifugus*.
   - **Why it matters here:** a template for pairing comparative selection scans with functional assays in primary cells — the structural-variation-plus-selection framing is directly useful to the Longevity Consortium U19 and to the sweeps/DeepSweep line of work.
   Shared `#interesting-papers_evolution`.
   https://www.nature.com/articles/s41586-026-10932-7
   ![fig](https://media.springernature.com/lw685/springer-static/image/art%3A10.1038%2Fs41586-026-10932-7/MediaObjects/41586_2026_10932_Fig1_HTML.png)

---

## Week of 2026-08-30

1. **Predictive design of tissue-specific mammalian enhancers that function in the mouse embryo** (first: Chen; senior: Stark; *Nature Genetics*, August 2026).
   - **Compact CNNs, not foundation models.** Pre-trained on E11.5 mouse **ATAC-seq** (heart, limb, midbrain), then **fine-tuned by transfer learning** on only **311–432 VISTA-validated enhancers per tissue**.
   - **15 of 15 designed enhancers were active in their intended tissue** in E11.5 mouse embryos (site-specific transgenic reporter, no background activity) — a **100% in vivo hit rate** from de novo sequences with no significant similarity to mouse or human genomes.
   - The two-step recipe is the whole result: models trained on **accessibility alone or enhancers alone** dropped PPV to **20.9–52.1%**, versus **≥70.6%** for the transfer-learned models.
   - Transfer learning **re-weights motifs toward tissue master regulators** (MEF2/heart, TWIST1/limb, SOX3/CNS) and **down-weights broadly-expressed factors** like CTCF — evidence the models learn regulatory grammar, not chromatin memorization.
   - Design used **Ledidi** gradient-based sequence optimization jointly against the accessibility and activity models; **≥69.7%** of high-scoring designs scored low in the two off-target tissues.
   - **Why it matters here:** this is the mammalian-in-vivo counterpart to the lab's MPRA-trained design work (CODA, synthetic CRE efforts) — and a direct existence proof that **modest, cheap training sets beat MPRA scale** for in-vivo enhancer design. Relevant to the synthetic-CRE and TRA design aims.
   Shared `#interesting_papers`.
   https://www.nature.com/articles/s41588-026-02729-1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2025/12/22/2025.12.22.695948/F1.large.jpg)

2. **Human brain organoids record the passage of time over multiple years** (first: Antón-Bolaños; senior: Arlotta; *Nature*, August 19 2026).
   - Brain organoids maintained and profiled for **over five years** — by a wide margin the longest sustained human-neural-tissue culture — by **adapting culture medium to sustain spontaneous neuronal activity** rather than merely keeping cells alive.
   - The organoids **kept developing, not just surviving**: cell types emerged in the correct developmental order, connectivity increased, and genes switched on/off on schedule.
   - The hardest evidence is **epigenetic**: **DNA methylation accumulated along the characteristic human developmental trajectory**, and after ~1 year organoids showed **postnatal-stage features**.
   - **Cells retain a memory of developmental time** — dissociated old organoids regenerate late-stage cell types; mixing old with young cells **restores neurogenic capacity, but only for late-stage neuron types**.
   - **Why it matters here:** a tractable substrate for **maturation-dependent regulatory variation** — the cell-state axis the lab keeps arguing matters more than cell type. Directly relevant to neuro/neurodegeneration framing and to any MPRA or CRISPR readout that needs a genuinely mature human neural context.
   Shared `#interesting_papers`.
   https://www.nature.com/articles/s41586-026-10877-x
   ![fig](https://mediasvc.eurekalert.org/Api/v1/Multimedia/ecf7545e-4c4d-4ae9-8593-c9cb99e710c4/Rendition/thumbnail/Content/Public)


---

## 🎉 Hot off the press — from the Reilly Lab!

1. **The Encyclopedia of DNA Elements** (first: ENCODE Project Consortium; senior: T. Reddy; *bioRxiv* 2026.07.06.731365, July 8 2026).
   - ENCODE's **capstone reference map** of genome regulation â 20+ years distilled into **>16,000 genome-wide experiments**, predominantly in **primary cells and tissues**.
   - Regulatory-element catalog anchored on **5.3 million DNase I hypersensitive sites** (essentially all accessible regulatory DNA), plus chromatin states, TF occupancy, nascent transcription, and **predicted functional consequences of non-coding variants**.
   - Expanded gene catalog: **~18,000 novel human lncRNA genes, ~150,000 novel transcript isoforms**, and transcript-stability maps across cell types/time.
   - Maps **regulatory-element ↔ gene interactions across >100 human tissues/cell lines at up to 10 bp resolution** (a vast loop-anchor network), plus parallel **mouse** developmental maps.
   - **Reilly Lab contribution:** as an **ENCODE Functional Characterization Center** (with the Sabeti & Tewhey labs), the lab supplies **MPRA + non-coding CRISPR** functional testing of candidate elements — the "does it actually regulate?" layer behind the catalog. (Full consortium author list not enumerable this run; credited at lab level.)
   👥 Reilly Lab: Steve Reilly
   https://www.biorxiv.org/content/10.64898/2026.07.06.731365v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/07/08/2026.07.06.731365/F1.large.jpg)
   <!-- celebrated: 2026-07-13 -->

2. **Long-term isolation and archaic introgression shape functional genetic variation in Near Oceania**
   (first: P. Reilly; senior: S. Tucci; *Science* adr6749, June 11 2026).
   - **177 new high-coverage Near Oceanian genomes** across 12 populations, analyzed alongside 1,284
     worldwide genomes — a major fill of a long-underrepresented region.
   - Ancestors of Near Oceanians interbred with **at least three distinct Denisovan-related groups**.
   - **The lab's MPRA functionally tested the archaic variants — 3,100+ that alter gene expression** —
     moving from "resurrecting" archaic DNA to showing it actively switches genes on and off.
   - Adaptive archaic variants are **enriched in the interferon-γ antiviral immune pathway**.
   - A Denisovan-derived **TRPS1** variant ties to **skeletal development**, echoing recurrent local
     adaptation in other global populations.
   👥 Reilly Lab: Steve Reilly, Jared Akers | alumni: Stephen Rong, Maggie Prentice
   https://www.science.org/doi/10.1126/science.adr6749
   ![fig](https://news.yale.edu/sites/default/files/styles/opengraph_image/public/2026-06/YN_world-map-genome-pacific.jpg?h=b1877eb9&itok=BwVxBfsQ)
   <!-- celebrated: 2026-06-15 -->

---

## Week of 2026-08-23

1. **Responsiveness of epigenetic aging biomarkers to longevity interventions in humans** (first: Sehgal; senior: Higgins-Chen; *Nature Medicine*, August 21 2026).
   - Builds **TranslAGE**, a harmonized database of **51 longitudinal interventional studies**, then recomputes **16 prominent epigenetic clocks plus 94 other DNAm biomarkers** on every one — so clock behaviour is finally comparable across trials instead of trapped in each paper's own pipeline.
   - The central question is **surrogate-endpoint validity**: a clock is only useful as a trial readout if it actually *moves* when you intervene. Most clocks were built to predict age or mortality cross-sectionally, and that is not the same property.
   - **Clocks trained on mortality or pace-of-aging respond most strongly** and agree with each other; first-generation chronological-age clocks are comparatively inert. The training target, not the algorithm, is what determines responsiveness.
   - **Pharmacological and lifestyle interventions drive the largest DNAm biomarker shifts** — but the paper's own framing of "longevity intervention" is broad (rapamycin and metformin sit alongside kidney transplant, gastric bypass, plasmapheresis, HBOT), so much of the signal is plausibly **disease-state reversal in specific patients rather than aging per se** — a caveat Isabel flagged when sharing it.
   - **Why it matters here:** this is the measurement-layer counterpart to the Longevity Consortium's sequence-layer work. If mortality-trained clocks are the responsive ones, they are the readouts worth pairing with regulatory-variant and comparative-genomics evidence.
   Shared `#interesting_papers`.
   https://www.nature.com/articles/s41591-026-04562-9
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41591-026-04562-9/MediaObjects/41591_2026_4562_Fig1_HTML.png)

2. **Functional impact of genetic background on variable expressivity in neurodevelopmental disorders** (first: Sun; senior: Girirajan; *Nature Communications*, August 2026).
   - Uses the **16p12.1 deletion** as a tractable paradigm for **variable expressivity**: same CNV, very different phenotypes, and the usual explanation ("genetic background") is rarely made mechanistic.
   - Design pairs **patient-family iPSC lines with CRISPR-engineered isogenic 16p12.1 deletions**, which separates the deletion's own effect from the background it lands in — the isogenic arm is what makes the comparison interpretable.
   - Finding: **the deletion and rare background variants jointly shape chromatin accessibility and expression of neurodevelopmental genes**. Background is not noise added on top; it is co-determining the regulatory state.
   - Cellular phenotypes are **family-specific** — altered inhibitory-neuron production and NPC proliferation — and **correlate with head-size variation** in the corresponding patients, tying the dish back to the clinic.
   - **CRISPR activation of individual 16p12.1 genes variably rescues** the defects through developmental signaling, and integrative analysis nominates regulatory hubs including **FOXG1 and JUN**. Variable rescue is itself the point: which gene matters depends on background.
   - **Why it matters here:** this is the clean statement of the problem the ClinVar/GREGoRi work has to survive — a variant's functional readout is background-dependent, which argues for testing in multiple genetic contexts rather than one reference line.
   Shared `#interesting_papers`.
   https://www.nature.com/articles/s41467-026-72598-z
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41467-026-72598-z/MediaObjects/41467_2026_72598_Fig1_HTML.png)

3. **Systemic epigenetic dysregulation as a driver of ageing and a therapeutic target** (first: Yücel; senior: Gladyshev; *Nature Reviews Molecular Cell Biology*, 2026).
   - Review proposing **"epigenetic fidelity"** — the capacity of chromatin regulatory systems to hold precise expression states — as the organizing variable, with aging framed as its progressive failure.
   - Four interdependent failure modes: **nuclear-architecture deterioration (lamina-associated domain breakdown)**, **loss of epigenetic memory via chromatin-modifying complexes such as PRC2**, **nucleosome alteration through replication-independent H3.3 accumulation**, and **transcription-factor-driven reprogramming**.
   - The argument is explicitly **systems-level**: these processes cross-regulate, so a local defect cascades into broader loss of cell-state maintenance — which is why single-target interventions tend to disappoint.
   - **Why it matters here:** the **transcription-factor reprogramming** arm is the actionable one for this lab — it predicts that aging shifts *which* TFs occupy regulatory elements, a hypothesis MPRA and comparative CRE work can test directly. Flagged in the Longevity Consortium channel with a specific suggestion to **look at AP-1 binding sites**.
   Shared `#longevity-consortium`.
   https://www.nature.com/articles/s41580-026-00958-0
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41580-026-00958-0/MediaObjects/41580_2026_958_Fig1_HTML.png)

---

## Week of 2026-08-16

1. **Uniform processing and analysis of IGVF massively parallel reporter assay data with MPRAsnakeflow** (first: Rosen; senior: Schubach; *bioRxiv* 2025.09.25.678548, posted September 29 2025; now out in *Genome Research*).
   - The **IGVF Consortium's MPRA focus group** standard: harmonized file formats plus **MPRAlib + MPRAsnakeflow**, a Snakemake pipeline taking raw MPRA reads all the way to counts, QC, and visualization.
   - Characterizes the technical variability sources that actually move MPRA results — **barcode sequence bias, outlier barcodes, and delivery method (episomal vs. lentiviral)** — and turns them into concrete best-practice recommendations.
   - Built explicitly for **cross-study integration**: uniform processing is the precondition for pooling MPRA datasets across labs and library designs.
   - **Why it matters here:** this is fast becoming the field-standard pipeline for exactly the kind of MPRA data the lab generates (scMPRAforge, brain-celltype-mpra, Locium screens) — worth a direct comparison against the lab's in-house processing choices, especially the barcode-bias and delivery-method corrections.
   Shared `#interesting_papers`.
   https://www.biorxiv.org/content/10.1101/2025.09.25.678548v2
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2025/09/29/2025.09.25.678548/F1.large.jpg)

2. **Plasticity of human microglia and brain perivascular macrophages in aging and Alzheimer's disease** (first: Lee; senior: Roussos; *Nature Genetics*, online August 11 2026).
   - Profiles **832,505 myeloid cells** (microglia + perivascular macrophages) from the prefrontal cortex of **1,607 donors** spanning the human lifespan and the full range of AD neuropathology — the largest reference of its kind.
   - Delineates **13 transcriptionally distinct subtypes across 6 subclasses**, and tracks how their proportions shift with aging and AD progression.
   - A **GPNMB-high, disease-associated microglial subtype** expands with AD pathology and shows **elevated phagocytic activity** rather than pure damage — a protective, not purely pathogenic, disease-state signature.
   - **MITF** is identified as the upstream regulator required to sustain this state, and the protective effect is shown to **depend on TREM2 signaling** in both human tissue and mouse models; cell-cell interaction analysis further flags APOE–SORL1 and APOE–TREM2 as the relevant signaling pairs.
   - **Why it matters here:** this lands directly on the lab's own (Drive-only, not yet in this repo) Microglia R01 draft, *"Accessing diseased microglia via synthetic regulatory elements and longitudinal imaging"* — its Aim 2 is built around measuring and synthetically targeting homeostatic vs. DAM microglial states. This paper supplies exactly the kind of molecularly defined DAM-state markers (GPNMB/MITF/TREM2) that Aim 2's synthetic-CRE design would need to build around, and is a strong citation for the R01's premise that DAM states are a druggable, trackable target.
   Shared `#interesting_papers`.
   https://www.nature.com/articles/s41588-026-02716-6
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41588-026-02716-6/MediaObjects/41588_2026_2716_Fig1_HTML.png)

3. **Investigating Data Size, Sequence Diversity, and Model Complexity in MPRA-based Sequence-to-Function Prediction** (first: Sheng; senior: Mostafavi; *bioRxiv* 2025.03.11.642630, posted March 13 2025).
   - Builds the **MPRA Dataset Collection (MDC)**: 150M+ labeled DNA subsequences pooled from 12 studies, mixing **random synthetic libraries and natural genomic sequences** with varied functional readouts (expression, splicing).
   - Systematically studies how **training data size, sequence diversity, and model complexity** trade off against how well a sequence-to-function model generalizes.
   - Key empirical result: models trained on **native genomic sequence are initially more accurate**, but models trained on **randomized sequence libraries eventually overtake them given enough data** — randomized sequences pack more distinct information per base than the genome does.
   - **Why it matters here:** this is a direct, concrete test of the "hold out the genome" debate that ran through `#interesting_papers` this week (Steve, Mackenzie, Grace, Aug 12) — the sticking point the group landed on is that "large enough" data is never the regime the lab actually operates in, so a smarter middle path (a data-embedding-guided choice of which sequences an MPRA library should even contain) may matter more for CODA/Malinois retraining than brute-force library scale.
   Shared `#interesting_papers`.
   https://www.biorxiv.org/content/10.1101/2025.03.11.642630v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2025/03/13/2025.03.11.642630/F1.large.jpg)

4. **Correcting signal biases and detecting regulatory elements in STARR-seq data** (first: Kim; senior: Reddy; *Genome Research* 31(5):877, 2021).
   - Identifies the **technical biases that explain most of the variance in raw STARR-seq signal** (fragment-level composition and mappability effects), rather than treating that variance as biological.
   - Builds a statistical correction model that **substantially improves precision and recall** for calling regulatory elements, including **repressive** elements that naive pipelines tend to miss entirely.
   - Controls false discovery despite the **strong local spatial correlation** inherent to reporter-assay signal tracks.
   - **Why it matters here:** an older paper, but Jared re-surfaced it this week as a reference point for signal-bias correction — directly relevant background for any STARR-seq-adjacent QC or construct-design discussion in the lab's own reporter-assay pipelines.
   Shared `#interesting_papers`.
   https://genome.cshlp.org/content/31/5/877

---

## Week of 2026-08-09

1. **Active learning of enhancers and silencers in the developing neural retina** (first: Friedman; senior: Cohen; *Cell Systems* 16(1), online January 7 2025).
   - Trains models to separate **enhancers from silencers built from the same CRX binding sites** — the case where a single TF activates in one context and represses in another, which sequence models routinely get wrong.
   - The core move is **active learning**: instead of training once on whatever the genome happens to contain, the model **nominates the sequences it is least certain about**, those get synthesized and measured, and the cycle repeats.
   - This attacks the real bottleneck directly — **the genome does not contain enough natural CREs** to teach a model the higher-order interactions among motifs, so genome-trained models mostly rediscover the same large-effect motifs a motif scanner would find.
   - Iterating the loop recovers **grammar rules that distinguish activation from repression**, not just which motifs are present.
   - **Why it matters here:** this is the formal version of the lab-meeting idea Mackenzie flagged — **design the next MPRA library where the model is struggling**, rather than tiling more genome. Directly applicable to CODA/Malinois retraining and to how the next brain-cell-type library gets specified.
   - Steve's read: active learning was a hot ML topic a few years back, but it is **a good reminder of its utility in data-limited spaces** — which is exactly the regime MPRA design sits in.
   Shared `#interesting_papers`.
   https://pubmed.ncbi.nlm.nih.gov/39778579/
   ![fig](https://www.cell.com/cms/10.1016/j.cels.2024.12.004/asset/5c9026dd-23fa-4cd7-a560-710de5539325/main.assets/gr1.jpg)

2. **Resolving systematic errors in widely used enhancer activity assays in human cells** (first: Muerdter; senior: Stark; *Nat Methods* 15, online December 11 2017).
   - Two plasmid artifacts corrupt reporter assays: the **bacterial origin of replication acts as a competing core promoter**, and **transfection itself triggers a type-I interferon response**.
   - The ORI effect produces **false negatives** — a real enhancer looks dead because the ORI is already driving the transcript that gets counted.
   - The IFN-I response produces **false positives and distorted rankings**, because interferon-stimulated genes light up as a consequence of the delivery method rather than the sequence being tested.
   - The fix is twofold: **use the ORI as the sole core promoter** so it is a known constant instead of a hidden competitor, and **pharmacologically block the IFN-I response** during the assay.
   - With both corrections, single-candidate luciferase, MPRA, and STARR-seq all clean up enough to support **genome-wide enhancer screens**.
   - **Why it matters here:** an older paper, but it landed in `#interesting_papers` this week and ran a 20-reply thread — these are exactly the confounders that show up when comparing MPRA constructs across cell lines, and they bear on current construct-design and orientation decisions.
   Shared `#interesting_papers`.
   https://www.nature.com/articles/nmeth.4534
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fnmeth.4534/MediaObjects/41592_2018_Article_BFnmeth4534_Fig1_HTML.jpg)

3. **Deep learning-guided design of cell type-specific AAV promoters** (first: S.K. Wang; senior: S. Wang; *bioRxiv* 2026.01.13.699371, posted January 14 2026).
   - Head-to-head comparison of **three strategies for designing cell-type-specific AAV promoters** from single-cell chromatin accessibility data, including **de novo generation by a deep model**.
   - **Deep-learning-guided design consistently beat the rational approaches** in vivo, targeting retinal ganglion cells and horizontal cells in mouse retina with **stronger and more specific expression**.
   - The synthetic promoters were **payload-agnostic** — they drove diverse transgenes well enough to both **record from and ablate** the targeted cells.
   - Activity **carried over into human retinal organoids**, the key translation signal: a sequence designed on mouse accessibility data still behaved in human tissue.
   - **Why it matters here:** this is the CODA thesis validated in a different tissue and a different lab, and it is the closest external benchmark for the Locium synthetic-promoter line — worth reading alongside the AAV off-target-toxicity and clinical-promoter-benchmark memos now circulating on that project.
   Shared `discovered`.
   https://www.biorxiv.org/content/10.64898/2026.01.13.699371v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/01/14/2026.01.13.699371/F1.large.jpg)

4. **Chorus: a unified interface for genomic sequence oracles** (first: Penzar; senior: Pinello; *software release (GitHub)*, 2026).
   - Puts **eight sequence-to-function models behind one API** — AlphaGenome, Enformer, Borzoi, ChromBPNet/BPNet, Sei, LegNet, EPInformer-seq, Cherimoya/CATv1 — so a question can be asked of all of them instead of one at a time.
   - The genuinely useful bit is **normalization**: every prediction comes back as an **effect percentile and an activity percentile**, calibrated against per-track CDF backgrounds built from thousands of sampled SNPs and genome-wide positions. That makes raw scores from different oracles **actually comparable**, which is the thing that normally blocks ensembling.
   - Each oracle runs in **its own conda environment**, which is what makes an eight-model install tractable at all; weights are **mirrored to HuggingFace** so the install path survives upstream churn (TFHub deprecation, dead Zenodo links).
   - Ships a **22-tool MCP server** — you can point Claude at it and ask in plain English for variant effects, region swaps, gene-TSS lookups, or cell-type discovery, and it picks the tool.
   - Supports **region replacement**: swap a synthetic sequence in for an endogenous element and predict accessibility across cell types — directly the CODA/synthetic-CRE design loop.
   - **Why it matters here:** it is a Pinello-lab release, and it is the closest thing yet to an off-the-shelf harness for the ensemble-of-oracles comparisons the lab keeps doing by hand. Worth a look for MPRAgent and for benchmarking against Malinois.
   Shared `#interesting_papers`.
   https://github.com/pinellolab/chorus

5. **Pangenome Graph Node-Phenotype Association shows GWAS-like quality results with only few individuals** (first: Carrette; senior: Muller; *bioRxiv* 2026.07.31.741971, July 31 2026).
   - **GraNPA** runs a GWAS-like association directly on a **pangenome variation graph** instead of on variant calls against a single reference.
   - Because a graph node *is* the variation, the same analysis covers **everything from SNPs to large structural variants** in one pass — no separate SV pipeline, and **no reference bias introduced by variant calling**.
   - Phenotype information is folded into the nodes to give each one a **Phenotype Score**; associated regions fall out as **statistically significant shifts in the PS distribution**, reported with positions and scores.
   - The headline claim is sample size: it recovered known loci from **a few dozen complete genomes** — the *Sub1A* submergence locus in rice from a **13-individual** graph, and the insertion behind white-headed cattle from a **24-individual** graph — with **no kinship or population panel required**.
   - Current limit is honest and clearly stated: **qualitative phenotypes only**.
   - **Why it matters here:** Erin flagged this for Tian as **an alternative attack on the rare-variant problem** — if the association unit is a graph node rather than a called variant, rare and structural variation stop being systematically invisible, and you stop needing hundreds of individuals to see them. Different lever than the FLARE/ChromBPNet route, worth knowing about.
   Shared `#interesting_papers`.
   https://www.biorxiv.org/content/10.64898/2026.07.31.741971v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/07/31/2026.07.31.741971/F1.large.jpg)

---

## Week of 2026-08-02

1. **Locus-Scale Massively Parallel Reporter Assays** (first: McGee; senior: Shendure; *bioRxiv* 2026.07.24.740649, July 28 2026).
   - Conventional MPRA element length was set by **microarray DNA synthesis limits, not biology** — nearly all MPRAs assay **sub-300 bp fragments** butted against a minimal promoter, while validated developmental enhancers are mostly **>300 bp** and super-enhancers span kilobases.
   - **LAMPRA** ("long @$$ MPRA") combines **combinatorial cloning, molecular barcoding, and paired long- + short-read sequencing** to measure regulatory output at **multi-kilobase** scale.
   - Proof of concept assays **36,000 × 5-kb synthetic cis-regulatory loci**, each built as a **5 × 1-kb random combination of enhancers, insulators and spacers** — so the design varies **identity, number, spacing, order and orientation** simultaneously.
   - The point is **combinatorial logic**: rather than scoring one element in isolation, it measures how CREs interact when assembled into a locus, the regime conventional MPRA cannot reach.
   - Why it matters here: this is the **length/architecture axis** our own MPRA platform is bounded by. Directly relevant to `scmpraforge` design space, to the **construct-orientation/promoter-contamination** questions raised by the Engreitz promoter-responsiveness paper, and to how far endogenous PEAR-seq readouts can be cross-checked against episomal ones in the GREGoRi aims.
   - Discovered-pass hit against the MPRA watch-topic.
   https://www.biorxiv.org/content/10.64898/2026.07.24.740649v2
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/07/28/2026.07.24.740649/F1.large.jpg)

2. **Decoding common and rare noncoding variant effects across cellular and developmental contexts** (first: Marderstein; senior: Montgomery; *Nature Genetics*, July 2026).
   - The **published journal version of the FLARE preprint** digested here on 2026-06-24 — worth re-reading now that it is final, since it is the closest published framing to Tian Xia's project.
   - Generates **3 billion deep-learning predictions of chromatin accessibility** across diverse **fetal and adult** cellular contexts, then uses them to prioritize functional noncoding variants.
   - Central dichotomy: **common variants are more cell-type-specific**, while **ultra-rare variants have larger and broader effects across cell types** — the frequency spectrum and the context-specificity spectrum are coupled.
   - **Strongest evidence of purifying selection sits in fetal neurons**, i.e. the constraint signal is developmental, not adult.
   - **FLARE** (Functional Lasso Analysis of Regulatory Evolution) folds evolutionary constraint into the prioritization and generalizes across **de novo mutations in childhood disorders, rare variants behind outlier adult brain expression, and common variants enriched for schizophrenia heritability**.
   - Steve's read in the lab thread: this is "**exactly the right paper**" for the direction Tian is pushing, but it **stops short of linking regulatory effect to trait** — that gap is the opening.
   Shared `#interesting_papers`.
   https://www.nature.com/articles/s41588-026-02619-6
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41588-026-02619-6/MediaObjects/41588_2026_2619_Fig1_HTML.png)

3. **Characterizing homology-induced data leakage and memorization in genome-trained sequence models** (first: Rafi; senior: de Boer; *bioRxiv* 2025.01.22.634321 v2, May 25 2026).
   - Standard train/test splits of genomic sequence **ignore pervasive within-genome homology**, so test sequences are often near-copies of training sequences — a **leakage** problem, not just a tuning problem.
   - Simulations show this leakage **inflates apparent model performance**; across a range of published genomics models, **test performance varies systematically with similarity to the training set**.
   - The failure mode is diagnostic: models do well on **distant** sequences (real generalizable rules) and well on **highly similar** sequences (memorized associations) — but memorization **breaks when homologs have functionally diverged**, which is exactly the case anyone cares about.
   - Practical consequence: reported benchmark numbers for sequence-to-function models are **not comparable** unless the split is homology-aware.
   - Why it matters here: Mackenzie Noon flagged it and Erin Gilbertson is **building her own training-partition implementation** to compare against — this bears directly on cross-species CRE prediction, where homology *is* the signal being modelled.
   Shared `#interesting_papers`.
   https://www.biorxiv.org/content/10.1101/2025.01.22.634321v2
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/05/25/2025.01.22.634321/F1.large.jpg)

4. **The expression modifier score (EMS) v2 enhances regulatory variant prioritization via Enformer-derived features and multi-task learning** (first: Takahashi; senior: Okada; *Communications Biology*, July 22 2026).
   - Rebuilds the Expression Modifier Score for prioritizing **causal regulatory variants**, with the largest gains in **tissues with small eQTL sample sizes, such as brain** — precisely where fine-mapping is weakest.
   - Attributes the improvement to three specific changes: **long-range sequence-interaction features (Enformer-derived)**, a **customized training loss**, and a **multi-task learning framework**.
   - Validated **out-of-population** on independent Japanese eQTL data, where it beat alternatives and supported **functionally informed fine-mapping** — a real portability test, not just held-out folds.
   - Combines with the gene-level **polygenic priority score (PoPS)** to prioritize complex-trait-causal regulatory variants, i.e. variant-level and gene-level evidence stacked.
   - Why it matters here: another entrant in the crowded variant-effect-predictor field that `mpac` must be benchmarked against; the small-sample-tissue claim is the interesting one for brain work.
   - No figure available — the article is currently posted as an unedited accepted manuscript.
   Shared `#interesting_papers`.
   https://www.nature.com/articles/s42003-026-10604-2

5. **Leveraging human genetic variation to therapeutically target hundreds of genes with dominant & dispensable disease alleles** (first: Ramey; senior: Capra; *medRxiv* 2026.03.26.26349431, March 27 2026).
   - Defines **"dominant & dispensable" (D&D)** disease alleles: in **haplosufficient** genes, one working copy suffices, so silencing only the pathogenic copy is curative in principle. Over **500 genes** qualify.
   - The trick is **mutation-agnostic targeting**: instead of aiming at the rare pathogenic variant itself, target **common heterozygous variants in linkage with it**, so one therapy covers many patients with different causal mutations.
   - Scale of the payoff: for some disease genes this makes **>80× more patients treatable** than mutation-specific strategies.
   - D&D alleles span **neurodegeneration, cardiomyopathies, retinopathies and diabetes** — the logic is not confined to one organ system.
   - Ships **genome-wide maps of common heterozygous targeting sites** to make the approach broadly usable.
   - Why it matters here: Erin Gilbertson raised it as the **inverse** of what the lab does — we go from common variation to function, this goes from common variation to a *handle* on rare high-effect alleles. Useful framing for the Locium synthetic-CRE/gene-therapy side and for the GREGoRi rare-disease aims.
   Shared `lab DM`.
   https://www.medrxiv.org/content/10.64898/2026.03.26.26349431v1
   ![fig](https://www.medrxiv.org/content/medrxiv/early/2026/03/27/2026.03.26.26349431/F1.large.jpg)

6. **Deciphering complete archaic introgression sequences in modern human genomes** (first: Suo; senior: G. Zhang; *bioRxiv* 2026.07.23.740208, July 24 2026).
   - **ASMaid** is an HMM framework that calls archaic ancestry from **haplotype-resolved pangenome assemblies** rather than short-read alignments to a single reference.
   - Because it integrates **both SNP genotype and structural-variation signals**, it recovers **more intact archaic segments** — the regions reference-based callers systematically lose.
   - Applied to **610 phased human genome assemblies**, non-Africans carry **~79.8 Mbp of Neanderthal** and **~8.3 Mbp of Denisovan** sequence, both **substantial increases over previous estimates**.
   - Reports archaic sequence in **structurally complex regions including centromeric contexts** — a class of introgression essentially invisible to conventional maps.
   - Discovered-pass hit against the archaic-introgression watch-topic; the direct comparison to make is against the **Near Oceania** callset, where the lab reconstructed 1.897 Gbp of archaic sequence including 831.9 Mbp Denisovan — different populations, different method, and a good external check on completeness claims.
   https://www.biorxiv.org/content/10.64898/2026.07.23.740208v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/07/24/2026.07.23.740208/F1.large.jpg)

7. **Balanced polymorphism in a floral transcription factor underlies the ancient rhythm of daily sex alternation in avocado** (first: Groh; senior: Coop; *PNAS* 123(31) e2606876123, July 28 2026).
   - Avocado and wild Lauraceae relatives run **heterodichogamy**: A-type plants open female-phase flowers in the morning and male-phase in the afternoon, B-types do the reverse, and the whole population is synchronized daily.
   - The dimorphism maps to **one locus — a pair of dominant/recessive haplotypes at *SDMYB***, an R2R3 MYB transcription factor from a subgroup tied to floral maturation and circadian hormone signalling.
   - Mechanism is **regulatory, not just coding**: the dominant allele carries nonsynonymous changes in conserved domains **and shows a cis-regulated phase delay** in diel expression that matches the delayed second anthesis of A-type flowers.
   - The haplotypes form an **ancient trans-species polymorphism** maintained by **negative frequency-dependent balancing selection** — whichever type is rarer has the mating advantage, so both persist across species boundaries.
   - Why it matters here: a clean textbook case of **balancing selection preserving a cis-regulatory allele over deep time**, and of a single TF's *expression timing* — not its presence — being the phenotypic switch. Good ammunition for the "regulation as a dial" framing.
   Shared `#interesting_papers`.
   https://www.pnas.org/doi/10.1073/pnas.2606876123
   ![fig](https://www.pnas.org/cms/10.1073/pnas.2606876123/asset/8ffad25f-6360-4faf-a081-bbd1ae0e0f34/assets/images/large/pnas.2606876123fig01.jpg)

---

## Week of 2026-07-27

1. **Massively parallel characterization and predictive modelling of neuronal regulatory variation** (first: Salomon; senior: Kircher; *bioRxiv* 2026.07.16.738760, July 17 2026).
   - A **lentiMPRA in human excitatory neurons** measuring **>46,000 naturally occurring variants across >27,000 candidate CREs** near **524 disease-associated genes** — the scale is what makes the negative results below trustworthy.
   - The resulting catalog **improves regulatory variant-effect prediction beyond state-of-the-art models**, so it functions as **training data and benchmark**, not just a result.
   - **Significant allelic effects occur at comparable rates among common, rare and singleton variants** — within MPRA-measurable effects, **allele frequency carries little information about per-variant regulatory impact**. That directly undercuts frequency-based prioritization of noncoding candidates.
   - What *does* predict effect is the element, not the allele: **baseline activity of the enclosing regulatory element and local sequence context** govern both **detectability and magnitude**.
   - Effects are **distributed across many transcription factors rather than concentrated in master regulators**, consistent with a **combinatorial enhancer architecture**.
   - Why it matters here: same design logic as **brain-celltype-mpra**, and "baseline activity gates detectability" is a hard **power-calculation constraint** for any MPRA screening disease variants — including the endogenous-readout work behind the GREGoRi U01.
   Shared `#interesting_papers`.
   https://www.biorxiv.org/content/10.64898/2026.07.16.738760v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/07/17/2026.07.16.738760/F1.large.jpg)

2. **Architectural chromatin interactions provide a framework for context-dependent gene regulation** (first: Likhite; senior: Moore; *bioRxiv* 2026.07.17.739237, July 20 2026).
   - Integrates **Hi-C, RNAPII ChIA-PET and CTCF ChIA-PET** with the **ENCODE cCRE registry** to classify promoter-centric contacts — the premise being that **chromatin interactions are several biologically distinct classes** that no single assay resolves.
   - Identifies a class of **candidate architectural promoter–enhancer interactions**: **recurrent across cellular contexts, broader promoter connectivity, and less dependent on linear genomic proximity**.
   - Many of the anchoring elements **switch between enhancer and CTCF-only states while the interaction itself stays stable** — "**dual-state**" regulatory elements.
   - Those dual-state elements **acquire context-specific TF inputs inside evolutionarily conserved architectural scaffolds**, supporting a model where **stable architecture is repeatedly repurposed for new regulatory programs**.
   - Genes connected to them are **enriched for developmental and signaling pathways** and show **increased expression specificity across cell types**.
   - Why it matters here: a **structural complement** to the lab's enhancer–gene work — architecture supplies the wiring, sequence supplies the switch — built directly on the **ENCODE registry the lab helps functionally validate** as an FCC.
   Shared `#interesting_papers`.
   https://www.biorxiv.org/content/10.64898/2026.07.17.739237v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/07/20/2026.07.17.739237/F1.large.jpg)

3. **Genetic trade-offs in fertility and longevity explain the maintenance of disease-associated alleles in humans** (first: Brigos-Barril; senior: Muntané; *Nature Ecology & Evolution*, July 21 2026).
   - Tackles the standing puzzle of **why disease-risk alleles persist** despite costs to health, testing the **life-history / antagonistic-pleiotropy prediction** that they survive by buying reproduction.
   - Across genome-wide data for **62 diseases plus longevity and fertility**, disease-risk alleles are on average associated with **reduced longevity and increased fertility**.
   - The subset that **raises both fertility and disease risk shows evidence of having been favoured by selection over the past ~50,000 years** — the trade-off left a **selection footprint**, not just a correlation.
   - **Mendelian randomization** detects a **causal effect of genetic disease liability on longevity**, but **no robust causal effect on fertility** — so the fertility signal reads as **pleiotropy**, not disease driving reproduction.
   - Why it matters here: supplies the **population-genetic rationale** for deleterious regulatory alleles sitting at appreciable frequency, which is the backdrop for the lab's **archaic-introgression and variant-effect** lines.
   Shared `#interesting_papers`.
   https://www.nature.com/articles/s41559-026-03140-z
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41559-026-03140-z/MediaObjects/41559_2026_3140_Fig1_HTML.png)

---

## Week of 2026-07-20

1. **An encyclopedia of human enhancer–gene regulatory interactions** (first: Gschwind; senior: Engreitz; *Nature*, July 15 2026).
   - Builds **ENCODE-rE2G**, a predictive model of enhancer-gene regulation trained on the largest benchmark to date: **10,356 CRISPR-perturbation element-gene pairs**, **30,000+ fine-mapped eQTLs**, and **569 fine-mapped GWAS variant-to-gene links**.
   - Applies the model genome-wide to build an **encyclopedia of >92 million enhancer-gene interactions** across **1,458 biosamples / 369 cell types and tissues**.
   - Beyond enhancer activity and 3D contact frequency, **promoter class and enhancer-enhancer synergy** turn out to matter for whether an enhancer actually drives its target gene.
   - Not a Reilly-authored paper, but a direct ENCODE4 companion resource to last week's ENCODE flagship — the Reilly Lab's own MPRA/CRISPRi perturbation data (as an ENCODE FCC) is the same kind of data this model is trained and benchmarked on.
   - Shared independently in two channels by Thanh-Thanh Nguyen ("this is out!").
   Shared `#interesting_papers` `#ukbb_crispri`.
   https://www.nature.com/articles/s41586-026-10781-4
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41586-026-10781-4/MediaObjects/41586_2026_10781_Fig1_HTML.png)

2. **Intrinsic promoter responsiveness dictates sensitivity to transcriptional activation by enhancers** (first: Tan; senior: Engreitz; *bioRxiv* 2026.06.25.734173, June 26 2026).
   - Compares **six reporter-assay designs** across **25,000 enhancer-promoter pairs**, finding that assay architecture itself biases measured enhancer-promoter "compatibility."
   - After removing those confounders, promoters differ **>100-fold** in intrinsic responsiveness to enhancer activation, while enhancers activate all promoters in a **similar rank order**.
   - Promoter output scales with enhancer activity via a **power law with a promoter-specific exponent**, modulated by core-promoter TF motifs — adding this exponent to the Activity-by-Contact model improves prediction of which genes are "skipped" by enhancers.
   - Flags a specific confound directly relevant to our own MPRA constructs: **upstream reporter designs can let the CRE initiate its own transcription** instead of the intended promoter, contaminating the measured signal — Grace Oualline and Mackenzie Noon cross-checked this against Reilly-Tewhey MPRA data and found the signal "seemed overwhelmingly promoter-like."
   Shared `#interesting_papers`.
   https://www.biorxiv.org/content/10.64898/2026.06.25.734173v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/06/26/2026.06.25.734173/F1.large.jpg)

3. **EpiBinder: a multimodal framework for cell-type-specific prediction and interpretation of transcription factor binding** (first: Solozabal; senior: Afek; *bioRxiv* 2026.07.06.736502, July 6 2026).
   - Adds **base-resolution DNA methylation + chromatin accessibility** as input modalities to a deep-learning TF-binding model, on top of sequence.
   - Improves TF-binding prediction by **up to 10% AUPRC** over sequence-only baselines across multiple human cell lines.
   - Produces **base-level attribution maps** flagging candidate methylation-sensitive binding sites and TF-TF dependencies.
   - Discovered-pass hit against the sequence-to-function watch-topic — relevant to adding epigenetic context to `malinois-coda`/`mpac`-style CRE activity models to resolve cell-type-specific ambiguity.
   https://www.biorxiv.org/content/10.64898/2026.07.06.736502v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/07/08/2026.07.06.736502/F1.large.jpg)

---

## Week of 2026-07-13

1. **Immune context unmasks regulatory effects of Neanderthal and Denisovan introgression** (first: Li; senior: Rotival; *bioRxiv* 2026.05.29.727880, June 1 2026).
   - An **MPRA of 4,161 introgressed variants** (Neanderthal + Denisovan) across three cell types, tested at baseline and under **immune/infectious stimulation**.
   - Central claim: an **immune / activated cell context "unmasks" regulatory effects** invisible at baseline — 94 variants' effects are specifically revealed or modulated by stimulation.
   - The strongest hit, **rs17713054-A** (linked to Neanderthal introgression and COVID-19 severity), boosts a TNF-α-responsive lung enhancer, upregulating **SLC6A20**.
   - Implication: **context-dependent** reporter assays recover **adaptive-introgression regulatory function** that resting-state MPRA misses — a design lesson for the lab's own introgression + single-cell MPRA work.
   - Surfaced while auditing papers affected by the **mpraflow / MPRAnalyze** bug, so worth reading with that caveat in mind.
   Shared `#interesting-papers_evolution`.
   https://www.biorxiv.org/content/10.64898/2026.05.29.727880v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/06/01/2026.05.29.727880/F1.large.jpg)

2. **Genome-wide absolute quantification of chromatin looping** (first: Jusuf; senior: Hansen; *Nature Structural & Molecular Biology*, 2026).
   - **Calibrates Micro-C against live-imaging** to convert contact frequencies into **absolute looping probabilities** across 65,929 loops genome-wide.
   - Loops are **rare**: mean pairwise looping probability **~1.2%**, maximum **~25%** — the looped state is the exception, not the rule.
   - **CTCF–CTCF loops (~2.2%) are stronger than cis-regulatory loops (<1%)**, reframing enhancer–promoter "loops" as **transient, low-probability** contacts.
   - A useful quantitative prior for **3D-genome / cross-species modeling** (why it was flagged in `#xspecies-modeling`).
   Shared `#xspecies-modeling`.
   https://www.nature.com/articles/s41594-026-01819-2
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41594-026-01819-2/MediaObjects/41594_2026_1819_Fig1_HTML.png)

---

## Week of 2026-07-05

1. **Somatic cancer variants enriched in Alzheimer's disease microglia-like cells drive inflammatory and proliferative states** (first: Huang; senior: Walsh; *Cell*, 2026).
   - **Classic cancer-driver somatic mutations accumulate in microglia** in Alzheimer's disease brains, without producing cancer.
   - Mutant microglial clones are **selected for survival and proliferation**, creating a persistent **inflammatory niche**.
   - The resulting chronic inflammation plausibly **kills neighboring "bystander" neurons**, linking clonal somatic selection to neurodegeneration.
   - Extends the somatic-mosaicism-as-disease-driver logic from neurons to **glia** — directly adjacent to the lab's own somatic-mosaicism work.
   Shared `#interesting_papers`.
   https://www.cell.com/cell/fulltext/S0092-8674(26)00341-7

2. **ATLAS — population-level disease locus discovery via differential attention in genomic language models** (first: Liu; senior: Zhang; *bioRxiv* 2026.02.09.704696, February 10 2026).
   - Compares **attention patterns from a pretrained genomic language model** between disease and control cohorts to localize disease loci **without variant calling or supervised training**.
   - Gene-level differential attention prioritizes candidates; a base-level pass **localizes signal to single-haplotype resolution**.
   - Validated on synthetic data and a **β-thalassemia cohort**; recovers known loci with **higher recall than GWAS** at low allele frequencies (down to 10%) and small cohort sizes (<200/group).
   - An unsupervised alternative to MPAC-style variant-effect prediction, worth tracking for rare-variant/small-cohort settings.
   Shared `#interesting_papers`.
   https://www.biorxiv.org/content/10.64898/2026.02.09.704696v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/02/10/2026.02.09.704696/F1.large.jpg)

---

## Week of 2026-06-28

_Quiet curated week (no new shares in the paper channels); both entries are from the weekly discovered-pass scan._

1. **Modeling cis-regulatory variation in human brain enhancers across a large Parkinson's Disease cohort** (first: Sigalova; senior: Aerts; *bioRxiv* 2026.03.15.711881, v2 2026).
   - **190 human donors (115 control, 75 Parkinson's):** long-read whole-genome sequencing + single-nucleus multiome of **anterior cingulate cortex and substantia nigra**.
   - **Cell-type-aware sequence-to-function deep-learning** predicts chromatin accessibility, then **scores how variants perturb enhancer activity** in each brain cell type.
   - Nominates **53,841 high-confidence cis-acting variants** that modulate **cell-type-specific enhancer accessibility**.
   - Closest external template for the **brain-cell-type MPRA atlas + MPAC**: the same "**predict accessibility, then score the variant**" logic, run in disease-relevant brain regions.
   - Direct hook for the lab's **PD / immune MPRA** thread — an orthogonal, model-based prioritization of Parkinson's regulatory variants to cross against MPRA allelic skews.
   https://www.biorxiv.org/content/10.64898/2026.03.15.711881v2
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/04/16/2026.03.15.711881/F1.large.jpg)

2. **BlueSTARR — deep-learning models of gene-regulatory perturbations from whole-genome reporter assays** (first: Majoros; senior: Reddy; *bioRxiv* 2026.03.27.714770, March 31 2026).
   - **BlueSTARR** is a retrainable framework trained on **whole-genome STARR-seq** (two cell lines + one drug treatment) to **prioritize variants never directly assayed**.
   - Turns a genome-scale reporter assay into a **variant-effect predictor** — the **train-on-reporter-data-then-predict** logic that underlies **MPAC**.
   - Recovers a genome-wide signature of **purifying selection against both loss- and gain-of-function** regulatory variants.
   - The **gain-of-function** signal is biased toward selection against **new cis-regulatory activity in closed chromatin proximal to genes** — i.e. the genome resists switching quiet regions on.
   - Supplies a **selection-aware prior** for ranking extreme-effect regulatory variants, complementing FLARE and the complex-trait-tails work digested last week.
   https://www.biorxiv.org/content/10.64898/2026.03.27.714770v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/03/31/2026.03.27.714770/F1.large.jpg)

---

## Week of 2026-06-24

1. **FLARE — common vs. rare noncoding variant effects across cellular contexts** (first: Marderstein;
   senior: Montgomery; *Nature Genetics*, June 15 2026).
   - **Common variants act cell-type-specifically**, while **ultra-rare variants have larger, broader effects**.
   - Built from **~3 billion deep-learning chromatin-accessibility predictions**.
   - Strongest **purifying selection falls in fetal neurons**.
   - Adds **evolutionary constraint** to prioritize extreme-effect noncoding variants.
   - Closest external analog to **MPAC + the brain-cell-type MPRA atlas** — a **frequency-by-effect hypothesis** our allelic skews can test.
   Shared `#interesting_papers`.
   https://www.nature.com/articles/s41588-026-02619-6
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41588-026-02619-6/MediaObjects/41588_2026_2619_Fig1_HTML.png)

2. **Global map of introgressed structural variation and selection** (first: Hsieh; senior: Eichler;
   *Science* adz7518, June 11 2026; PMID 42275491).
   - First **genome-wide catalog of archaic-introgressed SVs (≥50 bp)** across populations.
   - **Papua New Guineans carry the largest burden**, and a subset is **under selection**.
   - The **structural-variant complement** to our SNP/MPRA Near-Oceania work (adr6749).
   - Obvious integration: **intersect introgressed SVs with our archaic emVars**.
   Shared `#interesting-papers_evolution`.
   https://www.science.org/doi/10.1126/science.adz7518
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2025/06/24/2025.06.24.661368/F1.large.jpg)

3. **Distinct genetic architecture in the tails of complex traits** (first: Souaiaia; senior: O'Reilly;
   *Nature*).
   - Across **74 traits**, the **extreme tails depart from common-variant polygenicity**.
   - Adding **rare variants closes the gap** → **rare large-effect alleles drive the tails**.
   - A **frequency-stratified echo of FLARE** (rare = large effect).
   - Reinforces why **MPRA should prioritize rare / extreme regulatory variants**.
   - Discussed at **JAX–Yale journal club, June 25** (Tian Xia).
   https://www.nature.com/articles/s41586-026-10516-5
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41586-026-10516-5/MediaObjects/41586_2026_10516_Fig1_HTML.png)

4. **Derivation of elephant induced pluripotent stem cells** (first: Appleton; senior: Hysolli;
   *Nature Methods*).
   - First **elephant induced pluripotent stem cells (emiPSCs)**.
   - Achieved only by **suppressing the expanded TP53 retrogenes** behind elephant cancer resistance (**Peto's paradox**).
   - A tractable **in-vitro model** for the Longevity Consortium's **long-lived-species / comparative-regulation** arm.
   Shared `#longevity-consortium` + `#interesting_papers`.
   https://www.nature.com/articles/s41592-026-03136-4
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41592-026-03136-4/MediaObjects/41592_2026_3136_Fig1_HTML.png)

5. **Plasma proteomic signatures of cellular aging predict disease** (first: Ding; senior: Wyss-Coray;
   *Nature Medicine*).
   - ML on **>7,000 plasma proteins in 60,542 people**.
   - Yields **cell-type-specific aging clocks spanning 40+ cell types**.
   - The clocks **forecast incident disease**.
   - Consortium-adjacent context for **why cell-type resolution matters in aging** (watch-level).
   Shared `#longevity-consortium`.
   https://www.nature.com/articles/s41591-026-04446-y
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41591-026-04446-y/MediaObjects/41591_2026_4446_Fig1_HTML.png)

---

## Week of 2026-06-15

1. **SPROUT — steered plant promoter editing via rollout-guided edit flows** (first: anonymous;
   senior: anonymous; OpenReview 2026).
   - **Inference-time steering** applied to a pre-trained Edit Flow sequence model.
   - Uses **rollout-estimated utility** to tilt generation toward target **plant promoter activity**.
   - Not human CREs — but **inference-time goal-directed control of a pretrained generative model is directly applicable to CODA/Malinois**.
   - Shared by Mackenzie Noon. **⚠ VERIFY** (conference preprint, may be anonymous at this stage).
   Shared `#interesting_papers`.
   https://openreview.net/pdf?id=4AF7WSp7Cs

2. **MPRabc — MPRA-informed modeling of context-specific enhancer-gene interactions** (first: DeGroat;
   senior: Kreimer; *Nucleic Acids Research* 54:10, June 2026).
   - Integrating **MPRA-measured enhancer activity as a feature** sharply improves enhancer-gene link prediction across cell contexts.
   - Key point: **MPRA activity is a training signal, not just a validation step**.
   - Implies our **scMPRA and variant-MPRA outputs could power interaction atlases** for specific brain cell types.
   https://www.biorxiv.org/content/10.64898/2026.05.01.722242v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/05/05/2026.05.01.722242/F1.large.jpg)

3. **EnhancAR — evolutionarily-conditioned generation of functionally diverse enhancers** (first: Duncan;
   senior: Lu; bioRxiv, April 2026).
   - Autoregressive model trained on **1.7M human enhancer homolog sets**.
   - Learns **functional grammar from conservation**; generates novel enhancers **without per-cell-type MPRA labels**.
   - A **different generative prior than CODA**: evolution as the conditioning signal.
   - **Scales to cell types lacking MPRA data** — a possible complement for brain subtypes outside the Pew atlas.
   https://www.biorxiv.org/content/10.64898/2026.04.13.718170v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/04/15/2026.04.13.718170/F1.large.jpg)

4. **TRACE — ARG-based detection of archaic introgression without archaic genomes** (first: Zhang;
   senior: Moorjani; bioRxiv, March 2026).
   - Detects **archaic introgression from inferred ARGs alone** — no archaic genomes or unadmixed outgroups needed.
   - Recovers known Neanderthal/Denisovan signal and reveals **ghost admixture from uncharacterized hominins**.
   - In Oceanians, confirms **Denisovan enrichment consistent with super-archaic gene flow** — overlaps our Near Oceania paper.
   - **Orthogonal to haplotype-matching**; useful for refining Oceanian introgression maps.
   https://www.biorxiv.org/content/10.64898/2026.03.03.709416v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/03/04/2026.03.03.709416/F1.large.jpg)

5. **Genetic background shapes AI-predicted variant effects** (first: Schilder; senior: Koo; bioRxiv,
   April 2026).
   - The **pVEP framework**: the same clinical variant is predicted **pathogenic in some haplotype backgrounds, benign in others**.
   - Holds across deep-learning models for **protein structure, splicing, and noncoding regulation**.
   - Caution for MPAC: **allelic-effect predictions should account for background sequence context**, not just the focal variant.
   - **⚠ VERIFY** full results.
   https://www.biorxiv.org/content/10.64898/2026.04.04.715328v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/04/07/2026.04.04.715328/F1.large.jpg)

---

## Week of 2026-06-10

1. **PARM — regulatory grammar of human promoters from MPRA-trained deep learning** (first:
   Barbadilla-Martínez; senior: van Steensel; *Nature* 2026, NKI).
   - Small, cheap-compute **CNN trained on promoter MPRAs** predicts autonomous promoter activity genome-wide.
   - Learns **interpretable TF-motif grammar** in its layers.
   - **Designs synthetic strong promoters**.
   - An **independent promoter-side analogue to Malinois/CODA** and a benchmark for our enhancer-design models.
   https://www.nature.com/articles/s41586-025-10093-z
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41586-025-10093-z/MediaObjects/41586_2025_10093_Fig1_HTML.png)

2. **sc-lentiMPRA of synthetic enhancers: motif-affinity encoding of cell-type specificity** (first:
   Rühle; senior: Velten; bioRxiv 2026-02-27).
   - Single-cell lentiMPRA over **~160 affinity-controlled synthetic enhancers in ~190k cells**.
   - **Low-affinity motifs track TF level near-linearly**; **high-affinity motifs saturate / buffer**.
   - I.e. **motif affinity is a tunable knob** for graded cell-type specificity — exactly the lever CODA needs.
   https://www.biorxiv.org/content/10.64898/2026.02.27.708495v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/03/02/2026.02.27.708495/F1.large.jpg)

3. **Predicting non-coding variant effects with AlphaGenome** (first: Murphy; senior: Koo; *Cell Research*
   2026, Research Highlight).
   - Highlight of the **AlphaGenome long-range foundation model**.
   - Predicts variant effects well for **large, local signals** but **fails on subtle and distal effects**.
   - That gap is **exactly where MPRA / MPAC add orthogonal value** — a good citation for why experimental validation stays necessary.
   https://www.nature.com/articles/s41422-026-01249-1
   ![fig](https://media.springernature.com/m685/springer-static/image/art%3A10.1038%2Fs41422-026-01249-1/MediaObjects/41422_2026_1249_Fig1_HTML.png)

4. **Effects of introgressed Neanderthal alleles on present-day brain morphology** (first: Zeloni;
   senior: Marnetto; bioRxiv 2026-04-14).
   - Surviving **archaic alleles associate with brain-imaging phenotypes** despite genome-wide depletion of archaic ancestry in functional regions.
   - **Phenotype-anchored introgressed regulatory variants** — natural MPRA targets.
   - Bridges our **introgression and brain-MPRA threads**.
   https://www.biorxiv.org/content/10.64898/2026.04.14.718380v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/04/14/2026.04.14.718380/F1.large.jpg)

5. **Single-cell multiomics across nine mammals: cell-type regulatory conservation in the brain** (first:
   Anderson; senior: Cochran; bioRxiv 2025-08-06).
   - **Nine-species snRNA + snATAC atlas** scores cCRE conservation per cell type.
   - **Validates with MPRA in human neural cells**.
   - The **template the lab's Longevity Consortium cross-species work** is building toward; a precedent for the Pew brain atlas.
   https://www.biorxiv.org/content/10.1101/2025.08.06.668931
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2025/08/06/2025.08.06.668931/F1.large.jpg)

6. **Cross-species enhancer-AAV toolkit for cell-type-specific access** (first: Wirthlin; senior: Ting;
   bioRxiv 2026-02-23).
   - **Enhancer-driven AAVs that keep cell-type specificity across species**.
   - The **delivery end of the CODA thesis**.
   - A **benchmark / comparator for the Pew gene-therapy aim**.
   https://www.biorxiv.org/content/10.64898/2026.02.23.706695v1
   ![fig](https://www.biorxiv.org/content/biorxiv/early/2026/02/24/2026.02.23.706695/F1.large.jpg)

> Note (2026-06-10): a 7th candidate shared in `#longevity-consortium_p2_internal`
> (`biorxiv.org/.../2026.04.07.717039v2`) could not be verified — left in the inbox as `⚠ VERIFY`.
