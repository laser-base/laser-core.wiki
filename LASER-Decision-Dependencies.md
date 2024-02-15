||Knowns|Unknowns|
|:-|:-|:-|
|**Known**|- **measles**<br>- 200M+ agents<br>- 1K+ locations<br>- age based mixing<br>- SES properties<br>- maternal antibodies<br>- RI<br>- SIAs<br>- reactive interventions<br>- seasonality|- audience<br>- scenarios<br>- required features<br>- implementation language<br>- model building language<br>- user language(s)<br>- performance requirements<br>- hardware requirements<br>- cohort algorithms<br>- community implementations<br>- mathematical approaches<br>- transmission algorithms<br>- implementation algorithms<br>- file formats<br>- visualization choices<br>- suitable 3rd party ABM tools|
|**Unknown**|N/A|?|

```mermaid
---
title: "Decision Dependencies"
---

flowchart

    A(((desired audiences)))
    CA((cohort algorithms))
    CI((community</br>implementations))
    F((req features))
    FF((file formats))
    HW((hardware reqs))
    IA((implementation</br>algorithms))
    IL((implementation</br>language choice))
    MA((mathematical approaches))
    MDL((model development</br>language choice))
    P(((performance reqs)))
    S(((desired scenarios)))
    TA((transmission algorithms))
    UFL((user-facing language</br>choices))
    VIS((visualization</br>choices))

    A -->|target audience constrains</br>h/w choices| HW
    A -->|target audience expectations may</br>inform implementation language choice| IL
    A -->|target modelers informs</br>model development language choice| MDL
    A -->|informs scenarios| S
    A -->|target model users informs</br>user-facing language choice| UFL
    A -->|may inform visualization choices| VIS

    F -->|req features constrain</br>perf expectations| P

    HW -->|informs implementation</br>language choice| IL
    HW -->|h/w choices constrain</br>accessible audience| A

    IL -->|informs supported file formats| FF

    MA -->|inform implementation approaches| IA

    P -->|perf goals inform need</br>for cohort algorithms| CA
    P -->|perf goals may inform</br>community implementations| CI
    P -->|perf goals may constrain</br> available features| F
    P -->|informs h/w reqs| HW
    P -->|perf goals inform need</br>for implementation algorithms| IA
    P -->|perf goals inform need</br>for mathematical approaches| MA
    P -->|perf goals inform need</br>for transmission algorithms| TA

    S -->|scenario expectations</br>inform target audience| A
    S -->|inform req features| F
    S -->|inform perf expectations| P
```