# Contact Only

Even though Cholera is importantly and necessarily environmental, we want to explore contact-only transmission behavior first

## Single Node
We run for 5 years, seeding with a one-time initial outbreak of 0.25%. As long as the population is >~ 400,000, the outbreak seems to "take".
![image](https://github.com/user-attachments/assets/f4c3efe9-96a6-436b-aafb-dd4dedee3181)

Below explore how this varies by population and birth rate.

## 10 Nodes Varying by Population

Population varies from 1e5 to 1e7. Low Birth Rate (10):

![image](https://github.com/user-attachments/assets/03a383cd-d53f-4db0-8974-34648fb2e11e)

High CBR (40):

![image](https://github.com/user-attachments/assets/9c2696e2-7a8b-47db-9112-fbf9e3c4d085)

## Multi-Node, NOT Spatial

**25 independent nodes, varying by Initial Population and Birth Rate**

### S, I and Pop

![image](https://github.com/user-attachments/assets/45ab2591-5fb4-44ac-8f1c-95eaed07106c)

### SI Orbitals
![image](https://github.com/user-attachments/assets/5c419edf-38b6-4302-b2ca-810dec47e35f)

**Observations**
- As population increases, we're more likely to reach endemicity
- As birth rate increases, we're get more susceptibles more often, we should be more likely to reach endemicity with smaller initial populations?
- For any scenario in which endemicity is achieved, the curve and prevalence (as a fraction) are the same even as population and birth rates increase (??)

# Environmental Transmission
Now let's add environmental transmission. We won't review all the details of this additional route. The main feature is that contagion is shed into the environment and as a result doesn't decay away to nothing each timestep, but rather persists for some time.


### S, I and Pop
Outbreak removed.
![image](https://github.com/user-attachments/assets/f884cce7-9686-4b5f-8ab0-e05e81ce87fa)

**Sparklines!**
(Demonstrates seasonal outbreaks)
![image](https://github.com/user-attachments/assets/877acad1-7ce3-4f8a-9c0b-0ff2ec9435cd)


### SI Orbitals
![image](https://github.com/user-attachments/assets/aad4b995-db13-4ba7-96e7-d4edc284c1e5)

This plot compares contact-only, environmental-only, and combined transmission. It keeps y axis extents common across all plots.
![image](https://github.com/user-attachments/assets/70537600-7de1-45e7-a9a1-74ffe02ee4a1)
