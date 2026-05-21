# Possible improvements

The pipeline works end to end: the genetic algorithm finds good laps, those laps train the
neural network, and the network drives the track from the camera. The demo video shows all
of it.

A few directions that could take the project further:

- **More tracks.** The network currently learns one track well. Training on several tracks
  would push it toward driving layouts it has never seen before.
- **More varied expert laps.** The network can only be as good as the laps it learns from.
  Generating a wider range of good laps — different speeds and racing lines — would make it
  a more robust driver.
- **Beating the expert.** Because it imitates the genetic algorithm, the network can match
  it but never really surpass it. Reinforcement learning, where the car improves from its
  own driving, could let it go faster than its teacher.
- **A lighter, faster model.** Trying smaller architectures or different ways of giving the
  network a sense of motion, so it runs faster while driving just as well.
