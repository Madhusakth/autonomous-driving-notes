# Autonomous Driving Research Notes

A structured knowledge repository documenting my journey through modern autonomous driving, computer vision, machine learning, and end-to-end driving systems.

The goal is not to summarize papers, but to build a deeper understanding of how ideas evolve from research to production systems.

---

## Current Focus Areas

* End-to-End Autonomous Driving
* Vision-Language-Action Models
* World Models
* BEV Representations
* Multi-Camera Perception
* Occupancy Prediction
* Planning and Decision Making

---

## Repository Structure

```text
papers/
    bevformer.md
    uniad.md
    vad.md

concepts/
    attention.md
    occupancy.md
    world_models.md

roadmaps/
    autonomous_driving_roadmap.md
    end_to_end_driving_roadmap.md

diagrams/
    images/

career/
    interview_notes.md
```

---

# Learning Roadmaps

## Autonomous Driving Stack

* [ ] Perception
* [ ] Tracking
* [ ] Mapping
* [ ] Occupancy Prediction
* [ ] Motion Forecasting
* [ ] Planning
* [ ] End-to-End Driving

## Core Deep Learning Concepts

* [ ] Self Attention
* [ ] Cross Attention
* [ ] Temporal Attention
* [ ] Transformers
* [ ] Positional Encoding
* [ ] Vision Transformers
* [ ] Foundation Models

## End-to-End Driving

* [ ] BEVFormer
* [ ] UniAD
* [ ] VAD
* [ ] DriveLM
* [ ] Vision-Language-Action Models
* [ ] World Models

---

# Paper Notes

| Paper     | Status      | Notes               |
| --------- | ----------- | ------------------- |
| BEVFormer | In Progress | papers/bevformer.md |
| UniAD     | Planned     | papers/uniad.md     |
| VAD       | Planned     | papers/vad.md       |

---

# Concepts

| Concept              | Notes                    |
| -------------------- | ------------------------ |
| Attention            | concepts/attention.md    |
| Occupancy Prediction | concepts/occupancy.md    |
| World Models         | concepts/world_models.md |

---

# Research Maps

## Autonomous Driving Evolution

```text
Image Space Detection
        ↓
Multi-Camera Fusion
        ↓
BEV Representations
        ↓
Unified Driving Architectures
        ↓
End-to-End Driving
        ↓
Vision-Language-Action Systems
```

---

## Key Research Questions

### Perception

* How should multi-camera information be fused?
* What are the limitations of BEV representations?
* Can occupancy replace object-centric representations?

### Prediction

* How should uncertainty be modeled?
* What representations are most useful for planning?

### Planning

* What are the limitations of modular pipelines?
* When does end-to-end planning outperform modular systems?

### Foundation Models

* Can large multimodal models drive?
* What role do world models play in autonomous driving?

---

# Monthly Learning Journal

This repository also serves as a research journal.

For each month:

* Papers studied
* Concepts learned
* Insights gained
* Open questions
* Future reading plans

---

# Guiding Principle

Rather than asking:

> "What does this paper do?"

I try to answer:

> "Why was this paper needed, what problem does it solve, and how does it fit into the evolution of autonomous driving systems?"

Understanding the progression of ideas is often more valuable than understanding any individual paper.
