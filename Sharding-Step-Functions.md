Every timestep we loop over the population and do conditional updates. We have put a lot of work into getting these to execute as fast as possible. One thing we've only just started to look at is updating less frequently than once every timestep.

For example, in a Cholera-like model, we can have millions of susceptibility_timer values which need to be decremented each timestep. But these timers are typically initialized to values measured in months or years. What if instead of looping over an array sized 1e8 every timestep to decrement each non-zero value by 1, we did this update every 7 or 30 timesteps, and then decremented by 7 (or 30)?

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

Demonstrating this in LASER step functions like immunity timer and other time-consuming sections is TBD.