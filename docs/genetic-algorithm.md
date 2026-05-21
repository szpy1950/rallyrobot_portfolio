# How the genetic algorithm works

## The idea

Most self-driving projects train a neural network. I started with something simpler and
more direct: the car is driven by a fixed list of moves, one move per frame of the
simulation.

Each move is just two numbers:

- **throttle**: brake (-1), coast (0), or accelerate (+1)
- **steering**: left (-1), straight (0), or right (+1)

So a complete "driver" is just a long list like `[(1,0), (1,-1), (0,-1), (1,0), ...]`.
One lap is a few hundred of these moves. The genetic algorithm's only job is to find a
list that drives the track well.

## Evolution, step by step

It works like natural selection:

1. **Start random.** Create a population of random move lists.
2. **Test them.** Run each one on the track and give it a score (its "fitness").
3. **Keep the best.** The top drivers survive to the next generation.
4. **Mutate and breed.** Make new drivers by slightly changing the good ones.
5. **Repeat.** Over many generations, the drivers get better and better.

## Scoring (fitness)

A driver earns points for crossing checkpoints along the track in the right order, and a
big bonus for finishing the lap quickly. It loses points for crashing.

I tried to avoid hard-coding "do this exact thing here." I wanted the algorithm to find a
good racing line by itself, just from the simple goals: go far, go fast, don't crash.

## The trick that made it work: smart mutations

Random mutations almost never help. If you change one move in the middle of a lap, the
car usually just crashes somewhere else.

What worked was concentrating the mutations **right before the point where the car
crashes** — that's where the driving actually needs to change. And instead of changing a
single frame, I change a small window of frames and keep the new value for a moment, so
the mutation becomes a real maneuver (a turn, a brake) instead of a one-frame twitch.

![Where mutations are placed](assets/images/mutation_distribution_comparison.png)

## Why it's fast

During evolution nobody is watching, so there's no reason to draw the game. I made a
second, headless copy of the physics with no graphics at all. Since the algorithm tests
thousands of drivers, skipping the rendering makes a huge difference. I also rewrote the
crash detection so it checks the whole population at once with NumPy instead of one car
at a time.

![Headless physics matches the visual game](assets/images/physics_comparison.png)

## Running it on a cluster

I also made the algorithm run on an HPC cluster with MPI, so many machines evaluate
drivers in parallel. The tricky part was that the physics engine only allows one instance
per process, so launching many of them at once across the cluster (160 on a big job)
needed careful synchronization to start cleanly.
