#GroupedNMF

This is an alternated approach to the NMF algorithm generally used in extracting the spatial synergies from within the EMG data space.

This method is tailored to the experimental data of the laboratory of Human Motor Control and Computational Neuroscience, School of ECE, University of Tehran and therefore could possibly not yield expected results for other experimental datasets with differing structures. 

The data used has been recorded from 12 human subjects, during 7 training session, in each of which 5 trials were performed, with rest periods in between. Each trial consisted of five subtrials, or five types of movement, executed at a rotational order. 

The 8-channel EMG of five movements broken down into five subtrials each, is then reduced into a 5d synergy subspace which hypothetically better represnt learning dynamics. This number was reached using the "Variance Accounted for" or VAF metric and obviously might not stand true in other task designs. 

The base method originates in the 2003 NMF paper published by d'Avella et al. then refering to the methodology proposed as grouped-NMF or GNMF in V.C.K et al 2015 publication of the same name, this current algorithm, using novel cost functions, grouping method, and optimization and validation methods is proposed for the aforementioned structure of experimental data, with a focus on mid-to-long term learning durations of multiple sessions. 
