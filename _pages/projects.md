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

## fMRI Reproducibility Agent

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

## Cross-species developmental connectomes

*Pilot and feasibility work*

Regions of human cortex that mature latest are commonly characterized in terms of their expansion relative to other primates. However, expansion and connectivity have been shown to dissociate, and it remains unclear whether connectional divergence accounts for variance beyond that explained by expansion alone. The present work uses probabilistic tractography on open diffusion MRI from the PRIMatE Data Exchange (PRIME-DE), a developmental macaque cohort, to construct structural connectomes and compare cortical organization across species at matched maturational stages rather than in adulthood. The macaque connectomes are first benchmarked against published tracer connectivity in the same species, which measures directly how closely in-vivo tractography recovers known connection weights and how reliably it detects which connections are present.

## Probability coding across recording modalities

*Exploratory analysis*

Reward probability signals in ventral prefrontal cortex have been characterized both at fMRI resolution and in single-neuron recordings. However, these literatures have largely developed in parallel, as the two modalities are rarely applied to the same species under the same task. Using openly released macaque single-unit data together with published imaging results, the present work examines which decodable structure transfers across these levels of measurement, which of it generalizes across task context, and which is apparent at only one scale.

## Recovering population geometry from hemodynamic measurement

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

## Reliability field maps and gradient flows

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
