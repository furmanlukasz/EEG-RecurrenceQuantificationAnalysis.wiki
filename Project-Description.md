# Neurodynamics of the brain revealed by EEG recurrence analysis.
### W. Duch, K. Tołpa, S. Duda, Ł. Furman, M. Lewandowska, J. Dreszer.
### Neurocognitive Laboratory, Center for Modern Interdisciplinary Technologies, Nicolaus Copernicus University, Toruń, Poland.

Discovering fingerprints of mental states in EEG signals is quite difficult. EEG microstates are very short
meta-stable distributions of electrical potentials over the whole scalp. Cross-recurrence plots may show
more precisely patterns of meta-stable states that result from synchronization of oscillations between
different brain regions. We are using various types of hi-density (128 channels) EEG recordings in the
resting state and task-based experiments (Dreszer et al. 2020). Raw signals are cleaned from artifacts,
leaving 10.000 samples in 40 second segments per recording session. These signals are filtered using
wavelet analysis into 5 narrow frequency bands, delta, theta, alpha, beta and gamma. In each case we
have searched for combination of embedding, time-delay and similarity measures that can be used to
expose similar states, first for single channels and next for all channels.

EEG signals are quite difficult to analyze, standard methods of parameter estimation, such as the false
nearest neighborhoods (FNNs) for the embedding dimension m, and delayed mutual information for
choosing the delay time td, may not be sufficient. Metastable states are characterized by a long trapping
times (TT). For fixed embedding dimension both FNN and TT are rather stable and there is no correlation
between their values. For low embedding dimensions and small time delays discrete square structures
are formed along the diagonal, indicating that noisy point attractor states are present, separated by quick
transitions due to high amplitude random oscillations. Non-linear mapping of distances to colors help to
smooth the unthreshold recurrence plots and increase contrast. For neural signals hard threshold may
be replaced with soft version based on logit function simulating neural excitability. For distances d below
the peak of probability density function pdf(d) typical for fluctuations around average vector inside the
attractor basins it has relatively small values. For larger differences between state vectors logit values
quickly grow, showing significant differences mapped to color spectrum. Visualization of high-
dimensional trajectories of signals from selected channels using such algorithms like tSNE or UMAP
should reveal additional information about attractor basins and their relations.
Thoughtful selection of recurrence parameters and similarity measures between different segments of
the signal should help to reveal activation dynamics of various large-scale brain subnetworks.

J. Dreszer, M. Grochowski, M. Lewandowska, J. Nikadon, J. Gorgol, B. Bałaj, K. Finc, W. Duch, T.
Piotrowski. Spatiotemporal Complexity Patterns of the Frontoparietal Network Predict Fluid Intelligence:
Sex Matters. Human Brain Mapping 41(17), 4846-4865, 2020.