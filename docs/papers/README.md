# Related papers and projects

A reading list for taking this hub further. Every link was opened when the entry was added.
**Read first** marks the three to start with.

## How should robot data be recorded so that it can be replayed?

| | Paper | What to take from it for this repo |
| --- | --- | --- |
| **Read first** | Albert S. Huang, Edwin Olson, David C. Moore. *LCM: Lightweight Communications and Marshalling.* IROS, 2010. [link](https://doi.org/10.1109/IROS.2010.5649358) | A message system designed around logging and playback: every source feeds one path and a log replays through it, which is the rule the `pipeline` already follows. |
| | Steve Macenski, Tully Foote, Brian Gerkey, Chris Lalancette, William Woodall. *Robot Operating System 2: Design, Architecture, and Uses in the Wild.* Science Robotics, 2022. [link](https://arxiv.org/abs/2211.07752) | The design the rest of the field interoperates with; read it before shaping the future ROS 2 bridge and before choosing a recording format others can open. |

## When did each message really happen?

| | Paper | What to take from it for this repo |
| --- | --- | --- |
| **Read first** | Edwin Olson. *A Passive Solution to the Sensor Synchronization Problem.* IROS, 2010. [link](https://april.eecs.umich.edu/papers/details.php?name=olson2010) | Scans arrive over Wi-Fi and MQTT with jitter; this recovers sensor time from arrival time at ingest, which both the recorder and the SLAM worker need. |

## Which transport should carry scans and commands?

| | Paper | What to take from it for this repo |
| --- | --- | --- |
| | Wen-Yew Liang, Yuyuan Yuan, Hsiang-Jui Lin. *A Performance Study on the Throughput and Latency of Zenoh, MQTT, Kafka, and DDS.* arXiv, 2023. [link](https://arxiv.org/abs/2303.09419) | A measured comparison of the embedded broker's protocol against the alternatives, with a method that can be repeated on the house network. |
| | Angelo Corsaro, Luca Cominardi, Olivier Hecart, Gabriele Baldoni, et al. *Zenoh: Unifying Communication, Storage and Computation from the Cloud to the Microcontroller.* Euromicro DSD, 2023. [link](https://doi.org/10.1109/DSD60849.2023.00065) | The design of the transport the roadmap names for fleets, including storage and query, which overlap with what the recorder does here. |

## How does the SLAM worker map with no odometry?

| | Paper | What to take from it for this repo |
| --- | --- | --- |
| **Read first** | Stefan Kohlbrecher, Oskar von Stryk, Johannes Meyer, Uwe Klingauf. *A Flexible and Scalable SLAM System with Full 3D Motion Estimation.* SSRR, 2011. [link](https://doi.org/10.1109/SSRR.2011.6106777) | Hector SLAM runs on scan matching alone, the same constraint the hub has with an encoder-less car; its failure modes at speed are the ones to expect. |
| | Wolfgang Hess, Damon Kohler, Holger Rapp, Daniel Andor. *Real-Time Loop Closure in 2D LIDAR SLAM.* ICRA, 2016. [link](https://research.google/pubs/real-time-loop-closure-in-2d-lidar-slam/) | Separates a real-time front end from background loop closure, the same split as the per-car worker with a latest-frame mailbox. |
| | Rainer Kümmerle, Bastian Steder, Christian Dornhege, Michael Ruhnke, Giorgio Grisetti, Cyrill Stachniss, Alexander Kleiner. *On Measuring the Accuracy of SLAM Algorithms.* Autonomous Robots, 2009. [link](http://www2.informatik.uni-freiburg.de/~stachnis/pdf/kuemmerle09auro.pdf) | A metric that a replayed `.olivawrec` can be scored with, so that a recording becomes a regression test and not only a demo. |

## Open-source projects and datasets

| Project | What to read in it |
| --- | --- |
| [MCAP](https://mcap.dev) ([source](https://github.com/foxglove/mcap)) | A container format for timestamped robot logs with indexes and schemas; the candidate to replace or export from `.olivawrec`. |
| [rosbag2](https://github.com/ros2/rosbag2) | The recorder most robots use; its storage plugins and playback clock are the reference for `--replay-speed`. |
| [Rerun](https://github.com/rerun-io/rerun) | The viewer behind `--rerun`; read how it handles several timelines per recording. |
| [rumqtt](https://github.com/bytebeamio/rumqtt) | The embedded broker (`rumqttd`) and client used here. |
| [MQTT Version 5.0, OASIS Standard](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html) | Session, retained-message and last-will rules that decide what `status` means after a car disconnects. |
| [Zenoh](https://zenoh.io) | The transport to evaluate when there is more than one car or a bad network. |
| [copper-rs](https://github.com/copper-project/copper-rs) | A Rust robot runtime built around deterministic replay of a whole task graph. |
| [dora](https://github.com/dora-rs/dora) | A dataflow runtime in Rust; a possible host for the SLAM worker as a node. |
| [evo](https://github.com/MichaelGrupp/evo) | Trajectory evaluation tooling to score replayed sessions. |

## Where this could go next

- **Export recordings to MCAP.** Keep `.olivawrec` for speed, add an exporter so sessions open in other tools; LCM and rosbag2 show which metadata a log needs to stay replayable for years.
- **Stamp at ingest with a clock model.** Apply Olson's passive synchronisation per car, and store both sensor time and arrival time in the recording.
- **Turn recordings into a benchmark.** Score replayed sessions with the Kümmerle metric and evo, and track the result per commit of `olivaw-slam`.
- **Test Zenoh beside MQTT.** Repeat the measurements of Liang et al. on the real network before the fleet work starts.
