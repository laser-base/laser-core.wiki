The WASH intervention suppresses environmental transmission. A value of 0 is a no-op and a value of 1.0 is 100% suppression.

We create a scenario with 10 identical nodes with 5 million individuals each, and a CBR of 40. And we turn off contact transmission. We unleash an outbreak at t=40. We also add a "New Infections" reporting channel and plot literally and cumulatively.

With 10 identical nodes we "sweep" by using different values of WASH in each node. First, from 0 to 1.0:

![Screenshot from 2024-11-01 17-00-03](https://github.com/user-attachments/assets/037c94eb-5fea-41f4-9f0d-20ae22e1384d)

Observations:
100% WASH eliminates transmission (cyan flat line) as we'd expect.
The other values achieve a range of suppression of incidence as we might expect, though the results are perhaps more logarithmic than linear to the naked eye.

Since most of the discernible effect happens after ~90%, let's "sweep" from 90% to 100%:

![Screenshot from 2024-11-01 16-53-22](https://github.com/user-attachments/assets/ee9b557f-793e-4c5b-8f7e-878bcc344d5d)


Below is a non-cumulative plot, first sweeping from 0 to 1.0:

![Screenshot from 2024-11-01 17-02-12](https://github.com/user-attachments/assets/dd521f7c-cfac-4372-978f-a55a0e4baf55)

Then from 0.9 to 1.0:
![Screenshot from 2024-11-01 17-14-33](https://github.com/user-attachments/assets/c35900d7-4880-4f5b-afdf-f79440b55d4d)

and then zoomed in on the last two recurrent outbreaks which shows differentiation between WASH settings (0.9 to 1.0):
![Screenshot from 2024-11-01 17-14-53](https://github.com/user-attachments/assets/54106c44-a86b-4d9b-b597-75c1ebf4d1c6)

# Mid-Sim Intervention

Finally, while it's expected that a geographical region -- represented as a node or patch -- will have the same WASH value for the whole sim, we may want to test interventions which modify (usually increase) the WASH parameter. In the test below, we used a full SSA-like setup -- 41 nodes with varying populations and birth rates, and seasonality from data -- and we start with WASH values all driven from data, and then half way through we set every other node/patch to 100% (1.00). I disabled contact transmission just to make the effect more obvious. (The height of the red/prev curves seem shorted because the y axes adjusted for the fact that the S values go higher than before after the perfect WASH goes into effect). The purpose of doing every other node is to demonstrate that the mid-sim WASH change can be set spatially, not just globally.

![image](https://github.com/user-attachments/assets/d96140e6-6dc1-41e2-a24b-d77a029a671c)

Next we set WASH to 0 (off) for the first half of the sim, and then switch to 1 (on) everywhere for the second half. First with full transmission...

![image](https://github.com/user-attachments/assets/b222450c-efa6-4673-b232-cd83c85d49be)

.. and then environmental transmission only:
![image](https://github.com/user-attachments/assets/821a2f7d-ab48-4042-8358-65bb542d451b)
