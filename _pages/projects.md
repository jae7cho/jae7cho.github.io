---
layout: archive
title: "Projects and Interests"
permalink: /projects/
author_profile: true
---

{% include base_path %}

<style>
.figrow { display: flex; gap: 1.5em; align-items: flex-start; }
.figrow .figimg { flex: 0 0 31.5%; max-width: 31.5%; }
.figrow .figimg img { width: 100%; height: auto; display: block; }
.figrow .figimg-wide { flex: 0 0 42%; max-width: 42%; }
.figrow .figimg-wide img { width: 100%; height: auto; display: block; }
.figrow .figimg-tall { flex: 0 0 auto; }
.figrow .figimg-tall img { height: 420px; width: auto; max-width: 100%; display: block; }
.figrow .figlogo { flex: 0 0 24%; max-width: 24%; }
.figrow .figlogo img { width: 100%; height: auto; display: block; }
[data-theme="dark"] .figrow .figlogo img { filter: invert(1); }
.figrow .figtext { flex: 1 1 auto; min-width: 0; }
.figrow .figtext p:first-child { margin-top: 0; }
@media (max-width: 768px) {
  .figrow { display: block; }
  .figrow .figimg { max-width: 100%; margin-bottom: 1em; }
  .figrow .figlogo { max-width: 60%; margin-top: 1em; }
  .figrow .figimg-wide { max-width: 100%; margin-top: 1em; }
  .figrow .figimg-tall { margin-top: 1em; }
  .figrow .figimg-tall img { height: auto; width: 100%; }
}
</style>

Functional MRI has produced detailed maps of how the brain is organized, along with many reported differences in psychiatric conditions. However, using these measures for an individual depends on how stable, predictive, and biologically valid they are. My work contributes to a growing literature on each of these properties. I study what makes a measure reliable, from how the data are acquired to how they are analyzed. I then ask what that reliability allows a measure to predict about a person, and whether the prediction holds in independent cohorts. Through neural recordings, simulations, and cross-species comparisons, I also examine what fMRI signals reflect about the underlying neural activity.

## Measurement: does the number hold up?

A measure that changes between sessions, scanners, or analysis pipelines cannot be interpreted for an individual. These projects separate the sources of that variation so that they can be designed out.

### Multi-echo fMRI and the structure of test-retest variance

*Study design and power analysis*

Multi-echo acquisition is commonly evaluated by whether it raises a test-retest reliability coefficient. However, a coefficient can rise because measurement noise fell or because subject-stable artifact was retained, and the coefficient alone cannot tell the two apart. The present work estimates the variance components behind the coefficient for each echo and denoising arm in an open dataset of 198 participants scanned twice, 3 to 5 weeks apart, across four scanners, and reports reliability alongside criterion validity on the same runs. Importantly, the echo comparisons are made within a single acquisition (i.e., the individual echoes, their optimal combination, and the ICA-denoised series are the same data recombined), so they share subject, session, and scanner by construction. For task contrasts, this separates the between-session variance that more trials would remove from the variance that reflects a change in the person, which shows whether more trials or better acquisition is the more effective way to raise reliability.

### Reliability field maps and gradient flows

*Unpublished manuscript*

<div class="figrow">
  <div class="figimg">
    <a href="/images/JWC_OHBM2020.png">
      <img src="/images/JWC_OHBM2020.png" alt="Reliability field maps, gradient flow vectors, and ICC gradient maps across scan conditions and networks">
    </a>
  </div>
  <div class="figtext">
    <p>Reliability is typically reported as a single value per measure, which obscures whether a gain or loss came from within-individual or between-individual variation. The present work uses field maps and gradient flow vectors to separate the two, and applies them to functional connectivity across brain networks and task conditions. It also asks whether functional alignment improves the measurement of individual differences, comparing standard surface registration against connectivity-based hyperalignment and a connectivity shared response model.</p>
    <p><em>Related: Xu et al. (2023), Nature Methods.</em></p>
  </div>
</div>

### fMRI Reproducibility Agent

*In development · open source*

<div class="figrow">
  <div class="figtext">
    <p>Reproducing a published fMRI analysis requires reconstructing an executable pipeline from a prose methods section, a process that is time-consuming and error-prone even when carried out by experts. At present, there is limited tooling to support this translation. The present work develops an agentic framework that reads a published paper and generates a ready-to-run replication package, including BIDS metadata, an fMRIPrep configuration, statistical model definitions, a version-pinned container, and job submission scripts. The framework is implemented as a set of language-model agents that write to a single versioned specification, such that each decision remains inspectable. Importantly, every parameter in the resultant package is annotated with its provenance (i.e., whether it was stated in the paper or inferred, and on what basis), so that extraction and inference can be evaluated separately.</p>
  </div>
  <div class="figlogo">
    <a href="/images/aespa_transparent.png">
      <img src="/images/aespa_transparent.png" alt="AESPA: Agentic Extraction Schema for Preprocessing Analysis">
    </a>
  </div>
</div>

## Prediction: does it say something about the individual?

A group difference does not guarantee that a measure can rank individuals. With reliability known, I estimate the minimum detectable effect and the ceiling on prediction, which set what a given sample can show about individual differences.

### Individualized parcel geometry and adolescent internalizing symptoms

*Manuscript in preparation*

Individualized functional parcellations show that the size, shape, and position of cortical parcels vary between people. However, it remains unclear whether parcel geometry carries information about psychiatric symptoms in adolescence, when internalizing problems typically emerge. The present work fits individualized parcellations (gMSHBM, 200 parcels) to an adolescent cohort (n = 170) and tests whether parcel area, spatial dispersion, and displacement predict a composite of depression and anxiety symptoms, with the full model-fitting procedure re-run inside each permutation of the null. In the discovery cohort, geometry predicts symptoms out of sample (cross-validated r = 0.29), led by the spatial dispersion of a left lateral occipitotemporal parcel, and the same model does not predict symptoms in an external sample from the Healthy Brain Network. Split-half reliability of the geometric features is moderate (median ICC 0.41 to 0.44 in the discovery cohort), and the smallest effect each sample could detect is reported alongside each result.

## Validity: does it reflect the biology it is meant to?

An imaging measure can guide treatment when it tracks physiology that can be manipulated, and most of that physiology is studied in animals with invasive methods. These projects test whether quantities read from noninvasive imaging correspond to those measured in other species and at other scales.

### Recovering population geometry from hemodynamic measurement

*Manuscript in preparation*

<div class="figrow">
  <div class="figtext">
    <p>Communication between cortical areas can be described by a low-dimensional subspace, and there is evidence that this subspace is not fixed within a single behavioral event. Whether such structure could be recovered from a hemodynamic measurement is a separate question from whether it exists, and depends on what the measurement preserves rather than on temporal resolution alone. The present work forward-models experimental spiking data, recorded from macaque motor cortex during a reaching task, through a hemodynamic response function and samples the result as an fMRI acquisition would, then asks which features of the underlying population geometry survive. The limit comes from the length of the analysis window relative to the hemodynamic response rather than from how fast the data are sampled, so faster acquisition does not address it. This yields a concrete design target: how far apart in time two epochs must be placed before the difference between them can be recovered.</p>
  </div>
  <div class="figimg-wide">
    <a href="/images/M1Toy.png">
      <img src="/images/M1Toy.png" alt="Toy model: trial spiking binned into early and late halves, with subspace geometry recovered directly and through the hemodynamic transform, and the principal angle between halves in each case">
    </a>
  </div>
</div>

### Excitation-inhibition balance as a measurement

*Early analysis*

Cortical excitation-inhibition (E/I) balance is a leading mechanistic account of schizophrenia and autism. However, E/I cannot be measured directly in the living human brain, and is instead inferred by fitting a whole-brain circuit model to imaging data. Notably, under the homogeneous feedback inhibition control used throughout this literature, the inhibitory coupling inferred for a region is an exact linear function of the total structural input it receives, so any regional difference in that estimate reduces to a difference in the connectome. The present work measures how much of that connectome reflects tractography error, comparing probabilistic tractography in 120 marmosets against 143 published retrograde tracer injections in the same species. This gives a measured error for the structural input on which these E/I estimates depend.

### Social perception in awake marmoset and human movie fMRI

*Early analysis*

The human lateral visual stream contains a hierarchy of regions that respond to social information in natural movies, progressing from the visual features of a scene to the social interactions within it (McMahon et al., 2023). However, it remains unclear whether this hierarchy has a homologue in other primates, which bears on whether animal models can be used to study the circuits behind social perception deficits. The present work uses awake movie fMRI from marmosets and humans viewing the same film, annotates the film at five frames per second for the number, size, motion, and proximity of agents, and fits matched encoding models in both species. Importantly, the annotations also include motion energy, audio, and speech, so that a social response can be distinguished from the low-level visual and auditory features that accompany it.

### Cross-species developmental connectomes

*Pilot and feasibility work*

Regions of human cortex that mature latest are commonly characterized in terms of their expansion relative to other primates. However, expansion and connectivity have been shown to dissociate, and it remains unclear whether connectional divergence accounts for variance beyond that explained by expansion alone. The present work uses probabilistic tractography on open diffusion MRI from the PRIMatE Data Exchange (PRIME-DE), a developmental macaque cohort, to construct structural connectomes and compare cortical organization across species at matched maturational stages rather than in adulthood. The macaque connectomes are first benchmarked against published tracer connectivity in the same species, which measures directly how closely in-vivo tractography recovers known connection weights and how reliably it detects which connections are present.
