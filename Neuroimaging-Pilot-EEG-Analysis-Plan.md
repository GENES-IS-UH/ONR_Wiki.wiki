# Overview
Layout description of the EEG analysis plan for the neuroimaging pilot. This is specifically for the **secondary analysis**.

### Research Question/s
- Is dry-EEG data comparable to wet-EEG? Basically, do we get the same information across both systems? It is known that dry-EEG contains more noise in its signal than wet-EEG, this is pretty obvious when looking at the voltage range of the signal across segments. However, can it still capture spectral features that would be evident in wet-EEG? 
- If the spectral features (power) between dry-EEG system recordings are not comparable, could hair type be the reason why?

### Methods (data collection)
- Collect hair type data (type 1 = straight, type 2 = curly; between-subjects)
- Collect wet and dry-EEG data (4 recordings; wet = eyes open and eyes closed; dry = eyes open and eyes closed; within-subjects)

### Methods (EEG cleaning)
- Two separate EEG cleaning pipelines, one for dry-EEG and one for wet-EEG.
- Not all EEG recordings will "survive" this process, thus **not every subject will have 4 available recordings** for analysis

## Methods (Spectral Features Processing)
- Each EEG recording will be transformed using welch's method, which will produce a power spectrum
- **Power spectrum**: A vector of values representing power in the frequency domain (0Hz - Nyquist Frequency)

## Methods (Disaggregating the EEG data)
- Each EEG recording will produce a power spectrum, which can be disaggregated into more values.
- Disaggregating by frequency band: We can take the power spectrum values and transform them into 4 values, which represent average power within the frequency bands (delta, theta, alpha, beta)
- Disaggregating by topography: We can look at power values for each channel (electrode) and merge them into topographical regions such as frontal, temporal, parietal, occipital.

## Factors to consider
- Hair Type (type 1 vs type 2; between-subjects)
- EEG type (dry vs wet; within-subjects)
- EEG conditions (open vs closed; within-subjects)
- Frequency band (delta, theta, alpha, beta; within-subjects)
- Topography (frontal, temporal, occipital, parietal; within-subjects)

**Take-away**: When considering all of the within-subject factors and their levels, each person would have  2 (EEG type) * 2 (EEG conditions) * 4 (Frequency Bands) * 4 (Topography) = 64 data points. However, since there are so many data points, and comparing eyes open and eyes closed within a model in my opinion is not that meaningful, we can separate this into two datasets, one with eyes open and the other with eyes closed, which will give us **at most** 32 values per person (16 for dry and 16 for wet). 

## Analysis Plan

Considering that there are several within-subject factors (it is repeated measures) and that EEG data will inherently be missing/not usable for some participants, a **mixed-model** would be most appropriate. Due to the nature of EEG data being skewed to the right, we will most likely use a **gamma mixed effects model**.

There are several ways to answer the question of whether dry-EEG data is comparable to wet-EEG. 
- The first is to check to see if there are **global differences** in power between both systems, which would be represented by a main effect of EEG type in the model. 
- The next would be to look for more nuanced differences between systems, which would be represented by interactions. 
    - A significant interaction between EEG systems and Frequency Band will point to dry-EEG system being good at capturing brain activity at some frequencies (ex: high) but not others (ex: low). 
    - A significant interaction between EEG systems and Topography could point out that dry-EEG activity is more comparable to wet-EEG at some regions of the scalp but not others. Maybe if it is comparable in the frontal region but not the back, it could point to inherently more noise in the dry-EEG for occipital regions, making that data less reliable.
    - A significant interaction between EEG systems and Hair Type. This would indicate that if there are differences in brain activity between systems, that people's hair type is likely contributing to this.
    - Three way interactions may be meaningful for real world applications but might be overkill for this project. 

## Power Analysis (Inputs)
- **Effect size** is unknown so we will run the power analysis using a small (d = 0.2) and medium effect size (d = 0.5).
- **Design**:
    - Between-subjects: Hair type (2 levels)
    - Within-subjects: EEG type (2 levels), Frequency band (4 levels), topography (4 levels) = 32 data points per person
- **Power**: 0.80
- **Alpha**: 0.05
- **Correlation**: 0.5 (this is a guess)
- **Random Effects**: Taken care of by the ICC (also unknown)

## Gpower Analysis

Unfortunately, since Gpower does **not** have GLMM options, we can use a repeated-measures ANOVA as a proxy.

| Small Effect Size (`f= 0.1`) | Medium Effect Size (`f = 0.25`)|
|------------------------------|--------------------------------|
| <img width="649" alt="Screenshot 2025-04-01 at 5 08 08 PM" src="https://github.com/user-attachments/assets/2738d27d-4cd7-4e25-ad5e-564d99a6d4bb" /> | <img width="649" alt="Screenshot 2025-04-01 at 5 07 07 PM" src="https://github.com/user-attachments/assets/0c69d6f3-d812-4640-9f91-e6e9b1db27b8" /> |



## Using `SIMR` package
- I need to learn how to use this, resource guide below:
- https://humburg.github.io/Power-Analysis/simr_power_analysis.html





