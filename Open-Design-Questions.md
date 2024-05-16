As of May 15, 2024, here is a working list of open design questions where we have been experimenting with or at least considering alternative approaches.

* **"USEIRD" memory layout + index swapping.** Both Jonathan & Christopher have done extensive development & testing of this approach which seemed to offer a lot of promise. There are definite upsides, but downsides include the fact the index management is kind of a pain and routine immunization is a lot faster/easier if everyone is age-ordered.

* **numpy accelerations.** Jonathan has been experimenting with compiled C ctypes extensions which definitely are faster than numpy but create challenges for portability and also debugging. Christopher has been working with numba (details TBD). GPUs would be awesome if we can overcome portability challenges.

* **migration**. Jonathan has been experimenting with moving infected people away (and back again). Christopher has been using the Kurt Frey approach of "migrating infections".

* TBD

* TBD