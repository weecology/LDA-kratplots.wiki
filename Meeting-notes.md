### Meeting notes 5/30/18

- merged newabundance branch into master
- LDA results so far:
  - use granivores only -- the species that interact strongest
  - control plots and krat exclosure plots -- 5 topics is chosen by new AIC procedure
  - on krat exclosure plots, doing the analysis with 4 plots 1977-2015 or 8 plots 1988-2015 were very similar -- we decided to go with 4 plots and the longer time series. Keep the comparison plots, we might want to put them in the supplement.
- Changepoint model:
  - something is weird, since it was predicting a changepoint in 1948. Renata will try changing the dates to numerics (0, 1, 2, etc) instead of actual dates, this should help
  - still need to talk about the MCMC diagnostics with Juniper to make sure the model is doing what it is supposed to
- ideas related to keystone species/stability
  - looks like our results support the idea that keystones (krats) stabilize a community; i.e. the community without krats has more variation
  - Bailey's may be acting like a replacement keystone species on the krat exclosure plots: the LDA time series result seems to indicate that there is less variation on these plots when Bailey's arrives
  - the opposite is true on controls: arrival of PB corresponds to an increase in variability in the LDA time series
  - if we want to explore this in the paper, we may want to find an independent metric, some way to talk about variability in the communities as a time series, so we can correlate variability at the community level to the presence/absence of PB