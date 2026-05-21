# Rally Robopilot

This is a project about teaching a car to drive a rally track on its own.

The driving game itself was given to us as a starting point. The project has two parts
that work together: a **genetic algorithm** that figures out how to drive the track fast
(my main contribution), and a **neural network** that then learns to drive from the camera
image alone, by copying the algorithm. The genetic algorithm is the part I'll explain in
the most detail.

## Demo

The video below shows the same track driven three ways, side by side: a human player,
my genetic algorithm, and a neural network that learned to imitate the algorithm.

<video controls width="100%">
  <source src="assets/video/VideoML.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

## What's on this site

- **[How the GA works](genetic-algorithm.md)** — the main idea, explained simply.
- **[Results](results.md)** — lap times and the experiments I ran to tune it.
- **[The neural network](neural-network.md)** — the CNN that learns to drive from the camera.
- **[Possible improvements](whats-next.md)** — ideas to take it further.

The code lives here: [**GDbateaux/RallyRobotPilot_2025**](https://github.com/GDbateaux/RallyRobotPilot_2025)
