Every timestep we loop over the population and do conditional updates. We have put a lot of work into getting these to execute as fast as possible. And when we can use EULAs, we get the benefit of only having to operate on a fraction of the population. But in Cholera, for example, we don't have any EULAs and so we have to do operations on 1e8 agents. One optimization we've only just started to look at is updating less frequently than once every timestep, or time sub-sampling. This maybe possible when dealing with operations that having longer timescales (weeks or months or years).

In a Cholera-like model, we can have tens of millions of susceptibility_timer values which need to be decremented each timestep. These timers are typically initialized to values measured in months or years. What if instead of looping over an array sized 1e8 every timestep to decrement each non-zero value by 1, we did this update every 7 or even 30 timesteps, and then decremented by 7 (or 30)?

That approach can work but it gets pretty "chunky". Is there a better way?

What if we "shard" the population (array) into a set of equal-sized blocks and process/update one block at a time? For example, if our update resolution is 7 days, we'll process 1/7th of the population (array) each timestep. After 7 timesteps we'll have processed the entire population. When we do process agents, we move them forward 7 timesteps at once. This gets us our 7x CPU benefit, but maintains a finer resolution as we have individuals reaching 0 every timestep.

## Simplified Demo

Here's the result of doing this in a standalone demo/example.

![image](https://github.com/user-attachments/assets/684cdfe4-19d6-4b5f-b3c9-155407e3a268)

We have an array sized 1 million. We initialize it with integers uniformly distributed from 150 to 210. We decrement these each timestep. The plot is the number of elements in the array == 0 at any time. Each timestep we reset 1% of the 0-valued elements to a random value in the original range.

We do this 3 ways:

- Default
- Coarsely/naively: every 30th timestep we move everything forward by 30.
- Sharding

```
Total time spent in Default Decrement step: 0.4190 seconds
Total time spent in Sharded Decrement step: **0.0244 seconds**
Total time spent in Chunk Decrement step: 0.0154 seconds
```

Sharding gets us a big win on performance while losing almost nothing in our output.

## 2 Ways to Shard?
We can use contiguous shards or "strided" shards. The former seems like a much better use of memory, but could potentially not be randomized enough. If contiguous agents tend to be in the same node, then for any given node, the effect of sharding will be "chunky", I think. Also, numba needs a delta of 1, so numba would not be an option. Some experimentation is needed.

# LASER

## Immunity Timer

I explored the effects of applying this approach to one of the LASER step functions. I selected the immunity (susceptibility) countdown timer. The biggest time-user is transmission (~50%) and "ages" (~25%) but immunity timer is still time consuming and also has the advantage of being simple. The ages update also does a census for reporting and for transmission, so that will be explored 2nd.

We'll explore behavior and performance for both contiguous sharding and strided sharding. But first, let's establish the baseline.

### Baseline
![image](https://github.com/user-attachments/assets/0763e521-33e1-4c33-b3ac-9634a5b08520)

![image](https://github.com/user-attachments/assets/ba1ccb3b-8f94-4423-9a75-7effa7a76ca9)

(35seconds)

### Naive Time Subsampling

- Delta=8
- Down to 3 seconds from 35 (for do_susceptibility_decay)!

![image](https://github.com/user-attachments/assets/88825d42-6052-4eb2-b282-2847b8616d5f)

Gets the right basic form:
![image](https://github.com/user-attachments/assets/1198ecca-0a6c-440d-9ed2-2b3ebb1064fe)

But looking closer we see:
![image](https://github.com/user-attachments/assets/37fdae1f-9561-483e-bdad-13935c3dd12f)


### Contiguous Sharding
- Delta=8
- 4 seconds from 35!

![image](https://github.com/user-attachments/assets/15d6a6e1-06fc-49d7-b5af-6da221924f1c)

Gets the right basic form again:
![image](https://github.com/user-attachments/assets/f304ad55-aa78-4f2c-8616-bc5e536f32dc)

But looking closer we also see:
![image](https://github.com/user-attachments/assets/e4ee6cf8-b3e5-4584-bdb4-1ec2249ee3b7)

It seems that contiguous sharding is still quite fast like naive time sub-sampling but has some of the same "chunkiness" as naive. The reason is that the agents in our nodes tend to be contiguous so in any given node, the agents all move forward together by delta, so we don't gain much.

### Strided Sharding

- Delta=8 (same)
- do_susceptibility_decay=8.5s (2x slow as contiguous)

![image](https://github.com/user-attachments/assets/0755f42d-bc06-4fa0-a45b-a38165ed0995)

But now everything is smooth:

![image](https://github.com/user-attachments/assets/1d28fd91-2f21-438b-8f03-248b925f1257)

Zoomed in:

![image](https://github.com/user-attachments/assets/75efa2a2-be4d-4cfc-a64e-8a0bb43c698d)

## Observations

Strided sharding is a bit slower because it misses the benefit of zipping through purely contiguous data with an absolute minimum of cache misses, but it's still much faster than the original (8.5s vs 35s=**75%**) and maintains a nice smooth behavior.

## Optimal Delta?

![image](https://github.com/user-attachments/assets/12aa7c0c-b50a-48bc-8447-061d3bfd535e)

This plot shows the number of microseconds spent in the function as a function of the value of "delta" which is how many shards we use. As you can see, once we get to around **8**, we're in diminishing returns.

# Transmission
Time slicing the transmission code requires a bit more math than the timer functions. This is because we are:
- Counting the number of infectious and susceptible populations (by node).
- Doing ``delta`` days of transmission at once.

The plots below show both the SEIRW traces for the largest node and also the prevalence plots for the 5 largest nodes, for deltas from 1 through 7.

(Unfortunately I've lost the labeling of the value of delta for each plot, but since the plots are basically highly similar, hopefully the point still stands until I can regenerate properly labelled plots. Also, one of the 7 values of delta isn't here)

The total sim duration varied from 1:19 with delta=7 and 1:35 with delta=1. So there's an opportunity to shave off 15 seconds or about 15% of wall-clock time.

### Prevalence Plots across Largest Nodes
![laser_transmission_timesl-000](https://github.com/user-attachments/assets/83b308bd-0e60-4397-84bf-b4784f5ad3e6)
![laser_transmission_timesl-004](https://github.com/user-attachments/assets/cdc5c773-81b5-4849-881d-ffe518445d44)
![laser_transmission_timesl-012](https://github.com/user-attachments/assets/aef83e8c-1b81-48bf-9a1a-f4349c958c5f)
![laser_transmission_timesl-016](https://github.com/user-attachments/assets/fc9537c3-f3a4-43c2-9371-c5597baa481e)
![laser_transmission_timesl-020](https://github.com/user-attachments/assets/5c5e02e6-cf14-45a6-93bc-dcc164806653)
![laser_transmission_timesl-024](https://github.com/user-attachments/assets/958bc517-a5f2-4c58-beba-f4f1c0b72555)

### SEIRW Plots for Largest Node
![laser_transmission_timesl-026](https://github.com/user-attachments/assets/3ce072a0-4437-4463-8541-9f168e2d3813)
![laser_transmission_timesl-002](https://github.com/user-attachments/assets/01b1a5b5-8bff-48ce-bd7d-8eea8e3e4299)
![laser_transmission_timesl-006](https://github.com/user-attachments/assets/7a000a7c-29d5-4776-9d4d-7cc283ecd5c3)
![laser_transmission_timesl-010](https://github.com/user-attachments/assets/26af1a2e-d4a4-41b6-a60f-c2affc25c5e9)
![laser_transmission_timesl-018](https://github.com/user-attachments/assets/f11a3d1a-0fd6-41c0-9b8f-4089ef8d2a57)
![laser_transmission_timesl-022](https://github.com/user-attachments/assets/33655aed-8f5e-47fa-861e-e09a204714a9)
