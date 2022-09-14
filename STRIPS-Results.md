# Setup
Our experiments are based on 13 STRIPS-Compliant IPC benchmarks: Blocksworld, Gripper, Hanoi, N-Puzzle, Peg Solitaire, Parking, Zenotravel, Sokoban, Visit All, Elevator, Spanner, Logistics and Floortile.

For each experiment, we test each IPC domain with 3 different initial states over ten runs, and we use ten seeds randomly generated for each run. Also, we generate partial observations by randomly removing a fraction of the propositions of the states, and we generate noise by changing the value of a fraction of the observable propositions. All tests were performed on an Ubuntu 14.04 server with a multi-core Intel Xeon CPU E5-2630 clocked at 2.30 GHz with 16GB of memory. PDDL4J library [Pellier and Fiorino, 2018] was used to generate the benchmark data.


# Metrics

# Results

# References

[Pellier and Fiorino, 2018] Pellier, D. and Fiorino, H. (2018). Pddl4j: a planning domain description library for java. Journal of Experimental & Theoretical Artificial Intelligence, 30(1):143–176.
