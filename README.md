# Obstacle-Aware Soccer Dribbling for Quadruped Robots on Dynamic Terrain

**Trishit Mondal and Ameya D. Jagtap**

<!-- VIDEO -->

Full-resolution video: [navdrib.mp4](navdrib.mp4) (1920×1080, 2 min 26 s)

![Overview](figures/overview.png)
*One controller for navigation and dribbling (simulation; thin cyan line: the planned path; green disc: drop-off location).*

## Summary

Legged robots that share space with people must cross difficult terrain, keep clear of moving objects and, in some tasks, carry an object along as they walk. This work shows that a single learned planner can serve two such skills on a quadruped (Unitree Go2): **navigating obstacle courses** and **dribbling a soccer ball through them**.

The planner is a transformer that reads a short memory of onboard observations (terrain, surrounding moving objects and the robot's own state) and outputs a **timed path** that specifies both where to go and how fast. Waiting for a sliding wall, yielding to a pedestrian and slowing down at the ball are therefore part of the plan rather than separate avoidance rules.

- **Navigation:** a follower policy executes the path by acting in the latent space of a motion variational autoencoder (VAE) trained on a gait library, which keeps every movement natural.
- **Dribbling:** a separate policy moves the ball along the same path.
- **Perception:** moving objects are perceived without object classes, through learned segmentation of moving points, Kalman tracking and a map of safe walking velocities.
- **Training:** the planner imitates a privileged planner and is then refined with reinforcement learning. Every deployed component uses onboard inputs only.

In simulation, the controller crosses long courses with static barriers, moving walls, rolling balls and pedestrians, and delivers soccer balls along them.

## Method

![Controller overview](figures/architecture.png)
*Controller overview. The shared planner turns onboard maps, the robot state and the task (goal, or ball and drop-off) into a timed path, which the follower (through the motion-VAE decoder) or the dribbling policy executes. A weight on the estimated robot–ball distance mixes their joint targets.*

The controller receives only onboard measurements: the IMU and joint encoders give the base and joint states, and point clouds from a depth camera and a LiDAR give the terrain, the moving obstacles and the ball. A task is a lane of alternating navigation and dribbling sections. Navigation sections contain gaps, hurdles, low bars, walls and blocks, together with sliding walls, rising and falling bars, rolling balls and pedestrians. Each dribbling section holds one ball at a pick-up location and one drop-off location.

### Perception of moving obstacles

![Perception](figures/perception.png)
*(a) Point clouds of the last scans. (b) Points that belong to a moving object and (c) its track and estimated velocity, which the perception network learns to predict. (d) Safe-velocity map computed on board: green marks walking velocities free of predicted contact.*

A recurrent perception network jointly estimates the occupancy and velocity of the cells around the robot, without obstacle-class labels. Its predictions are summarised as a map of safe walking velocities, a compact description of the local dynamic scene for the planner.

### Shared planner

![Planner](figures/planner.png)
*One token per planning step; the tokens of the last few seconds pass through transformer encoder layers to give the timed path (colour: planned speed). Here the robot slows while a bar crosses the lane and speeds up after it.*

### From the timed path to joint targets

![Executors](figures/executors.png)
*The navigation follower reads the path points at fixed time steps, so their spacing encodes the planned speed, and acts through the frozen motion-VAE decoder. The dribbling policy keeps the ball close to a reference point that moves along the path. A distance-based weight blends the two.*

The navigation follower acts in the latent space of a frozen motion VAE. A single network can therefore select diverse gaits (stepping, leaping and crawling) while its motions stay within the learned gait library. The dribbling policy is trained on randomly generated reference paths, so it can follow any path the planner produces. A distance-based handover blends the navigation and dribbling policies without abrupt changes.

![Motion VAE](figures/motion_vae.png)
*Latent space of the motion VAE (t-SNE). Each point is the encoder's latent at the start of a motion segment, coloured by (a) forward speed, (b) sideways speed and (c) body height. No skill labels are used.*

## Results

All results are obtained in simulation. An evaluation course is a lane of about 180 m with randomly drawn layout, obstacle sizes and obstacle motions.

![Navigation through static obstacles](figures/navigation_static.jpg)
*Navigation through static obstacles (multi-exposure; numbers give the order). The follower crosses a hurdle, a gap, a wall and a low bar with one network.*

![Moving obstacles](figures/moving_obstacles.png)
*Navigation and dribbling among moving obstacles (three moments per encounter; thin cyan line: the planned path).*

![Dribbling over terrain](figures/dribbling_terrain.jpg)
*Dribbling over terrain (multi-exposure). The dribbling policy moves the ball over a ramp, stairs, waves, blocks and a hill.*

![Full run](figures/full_run.jpg)
*A run along the full lane. (a) Top view, robot (blue) and ball (orange) every 0.5 s. (b) Frames from behind the robot.*

![Evaluation](figures/evaluation.png)
*Evaluation over random courses (313 runs with static obstacles, 314 with static and moving obstacles, on the same courses; bars: 95 % Wilson intervals). (a) Sections passed without and with the ball. (b) Encounters passed per obstacle type. (c) Causes of failed sections.*

Removing the planner's view of moving obstacles reduces the share of runs that deliver a ball from about 70 % to about 20 %, which shows that avoidance comes from the plan. Most remaining failures occur in contact with a moving obstacle, so anticipating moving obstacles is the main open challenge. Richer motion models for the tracked objects and transfer to the physical robot are the next steps.
