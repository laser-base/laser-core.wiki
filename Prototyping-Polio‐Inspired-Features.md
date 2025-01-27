# Reactive Interventions

## Intent
The goal here was to show we could have (vaccine) interventions that are targeted in time and space, based on measured incidence or prevalence, in addition to or in contrast to pre-scheduled interventions.

## LASER Approach
This is relatively straightforward, assuming we are reporting incidence and prevalence by time and space, mid-simulation, and can adapt our SIA (or related) intervention to have access to the latest reports.

In my prototype, Incidence and Prevalence reporting were already being done and we already had an SIA component. Reporting can be a performance hit in LASER if done as a standalone component or step. But in my laser-polio prototype, I was already doing reporting of S,E,I(infectious),R,W and Incidence by node and timestep, in a performant way. These report channels are in the centralized model instance which is passed to components and so the necessary data is available to the SIA component. It's possible, depending on exactly how things are ordered, that the intervention component has access to the previous timestep and not the current timestep. I imagine either approach is usable, but the modeler probably wants to know exactly which they are using. That will be in their control.

In my prototype, I added code to the SIA component in which I checked every week (every 7 time steps) for incidence by node over the previous week, and distributed vaccine interventions to the nodes with over 1000 infections based on a (nominal and deterministic) ratio of of 1000:1 for infections to observed cases. These vaccines were distributed to 75% of susceptibles. None of that is very hard and JENNER can give numpy code to do that if one wants.

### Age-Targeted Interventions

A quick note on age-targeting. There is no inherent need to have an age or even date_of_birth property in LASER, so we only add if we are going to need it and use it. For scheduled, age-targeted interventions, we can and may prefer to use timers. And even for age-based transmission/mixing, we may use timers. But for reactive interventions, if we want to target agents specifically by age, and not just target susceptibles as a proxy for age, we will almost certainly want an age or dob property. There is a discussion elsewhere on the tradeoffs involved in those choices. In short, dob requires less maintenance (routine updating) if you find it sufficiently intuitive to work with.

## Results & Oservations

![image](https://github.com/user-attachments/assets/0a5ecfa3-c441-42e3-8f5a-6026c024518e)
In the plots above, we see some nodes where outbreaks start to take off, and get "nipped in the bud", at least at a qualitative level. I did not do any quantitative analysis or testing. 

### Performance Considerations

I didn't measure exact performance impact but no noticeable slowdowns were perceived.

***

# Personal Transmission Heterogeneity

## Intent

## LASER Approach

### Specific Design Concerns

## Results & Oservations

### Performance Considerations

***

# Age-Based Mixing

## Intent

## LASER Approach

### Specific Design Concerns

## Results & Oservations

### Performance Considerations

***

# Vaccine Transmission & Reversion

## Intent

## LASER Approach

### Specific Design Concerns

## Results & Oservations

### Performance Considerations
