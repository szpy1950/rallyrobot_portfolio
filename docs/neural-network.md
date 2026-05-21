# The neural network

The genetic algorithm can drive the track, but it does it by following a fixed list of
moves it worked out in advance. It doesn't actually *look* at the track. The next part of
the project is a neural network that learns to drive from the camera image alone.

This is **imitation learning**: the genetic algorithm is treated as the "expert," and the
neural network learns to copy its driving.

## The pipeline

```mermaid
flowchart LR
    A[Genetic algorithm<br/>best laps] --> B[Replay in the game<br/>save camera image + control<br/>for every frame]
    B --> C[Dataset<br/>image to control]
    C --> D[Train the CNN]
    D --> E[The CNN drives<br/>from the camera alone]
```

So the algorithm generates clean, optimized laps for free, and those become the labelled
examples the network learns from — no human has to drive hundreds of laps by hand.

## The data

Each training example is:

- **Input:** what the car sees. The camera image is resized to 128×128, and **4 frames in a
  row** are stacked together. One image can't tell you how fast you're going or which way
  you're turning, but a short stack of frames can — it gives the network a sense of motion.
- **Label:** the control the expert used at that moment — four on/off values:
  *forward, back, left, right*.

To get more data and balance left vs right turns, each lap is also **mirrored**
(flip the image left-right and swap the left/right controls). That doubles the dataset for free.

## The network

The model is a convolutional neural network based on NVIDIA's well-known self-driving
architecture ("PilotNet"). Five convolution layers read the image and find the useful
visual features (the road edges, the direction of the turn), then a few fully-connected
layers turn those features into the four control outputs.

![The CNN architecture](assets/images/cnn_architecture.png)

- **5 convolutional layers** (24 → 36 → 48 → 64 → 50 filters), each with batch
  normalization and ReLU. The image shrinks (128 → 9) while the network looks for
  higher-level features.
- **Fully-connected head** (100 → 50 → 10 → 4) with dropout to avoid overfitting.
- **4 outputs**, one per control. They're independent on/off values rather than a single
  choice, so the car can do combinations like "accelerate **and** turn left" at the same time.

## Training

- **Loss:** binary cross-entropy on the four outputs (each control judged on/off
  separately).
- **Class balancing:** the car holds *forward* almost the whole lap, so without help the
  network would just learn "always go straight." The rarer controls (back, left, right) are
  given more weight so the network actually pays attention to them.
- **Optimizer:** Adam, 30 epochs, an 80/20 train/validation split, keeping the best model
  on the validation set.

## Result

After training, the network drives the track from the camera image only — no genetic
algorithm and no checkpoints at run time. The [demo video](index.md) shows it next to a
human and the algorithm on the same track.
