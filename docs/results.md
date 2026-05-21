# Results

## It learns to drive the whole track

![A lap found by the algorithm](assets/images/full_track_map.png)

After tuning, every run finishes the lap, with times around **36–38 seconds**. The best
run came in at 36.7 s. The path above is one of the laps the algorithm found on its own.

## Experiment 1 — how many checkpoints?

Checkpoints guide the car along the track. With too few, the algorithm has almost no
guidance; with too many, it's forced to stick closely to the reference line instead of
finding its own. I tested several values and settled on **30**.

![Checkpoints vs lap time](assets/images/gates_vs_laptime.png)

## Experiment 2 — population size

A bigger population explores more options but costs more compute time. I swept the
population size from 16 up to 192 to see the trade-off between lap time and how long a run
takes. **96** turned out to be a good balance.

![Population vs lap time and compute](assets/images/population_vs_laptime_compute.png)

## Making it fast

The slowest part of the whole thing was checking for crashes. I rewrote it to test the
entire population at once with NumPy, which made fitness evaluation about **58× faster**
(roughly 25 s down to 0.4 s for a batch). That speed-up is what made the bigger
experiments and the cluster runs practical.

![Profiling the fitness evaluation](assets/images/profile.png)
