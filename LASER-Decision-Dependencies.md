||Knowns|Unknowns|
|:-|:-|:-|
|**Known**|- **measles**<br>- 200M+ agents<br>- 1K+ locations<br>- age based mixing<br>- SES properties<br>- maternal antibodies<br>- RI<br>- SIAs<br>- reactive interventions<br>- seasonality|- audience<br>- scenarios<br>- required features<br>- implementation language<br>- model building language<br>- user language(s)<br>- performance requirements<br>- hardware requirements<br>- cohort algorithms<br>- community implementations<br>- mathematical approaches<br>- transmission algorithms<br>- implementation algorithms<br>- file formats<br>- visualization choices<br>- suitable 3rd party ABM tools|
|**Unknown**|N/A|?|

**_Goal_**: Reduce the number of `Known Unknowns` (top right) by moving them into the `Known Knowns` quadrant (top left).

TBD: How do we assess the size of the `Unknown Unknowns` quadrant (bottom right)?

Q: Is the size of the `Unknown Knowns` quadrant (bottom left) important?

```mermaid
---
title: "Decision Dependencies"
---

flowchart

    A(((desired audiences)))
    CA[[cohort algorithms]]
    CI[[community</br>implementations]]
    F[(req features)]
    FF{{file formats}}
    HW[hardware reqs]
    IA[[implementation</br>algorithms]]
    IL[\implementation</br>language choice/]
    MA[[mathematical approaches]]
    MDL[\model development</br>language choice/]
    P{performance reqs}
    S[(desired scenarios)]
    TA[[transmission algorithms]]
    UFL[\user-facing language</br>choices/]
    VIS[\visualization</br>choices/]

    A <--> HW
    A --> IL
    A --> MDL
    A <--> S
    A --> UFL
    A --> VIS

    F <--> P
    F --> TA

    HW --> IL

    IL --> FF

    MA --> IA

    P --> CA
    P --> CI
    P --> HW
    P --> IA
    P --> MA
    P --> TA

    S --> F
    S --> P

    %% style examples
    %% style FF fill:#f9f;
    %% classDef bigFont font-size:16pt;
    %% class HW bigFont;
    %% create a styled class
    classDef boldFont font-size:13pt,font-weight:bold;
    %% apply boldFont class to A, S, and P nodes
    class A,S,P boldFont;
```