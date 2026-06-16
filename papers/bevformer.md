# BEVFormer

## What?

A transformer-based method that learns Bird’s Eye View (BEV) representations directly from multi-camera images for 3D object detection and segmentation.
It replaces explicit depth-based lifting with attention-based feature aggregation across space and time.

---

## Why?

Earlier BEV pipelines (like Lift-Splat-Shoot style methods) depend heavily on predicted depth to project image features into BEV space.
This creates a cascading failure problem where depth errors directly lead to incorrect BEV geometry and degraded detection performance.

---

## Key Ideas

* **Query-based BEV representation**: BEV grid cells are learnable queries that extract relevant information from image features.
* **Spatial cross-attention**: BEV queries attend to multi-camera image features using camera geometry to sample relevant regions.
* **Temporal modeling via BEV memory**: Uses previous BEV features to provide motion and occlusion-aware context.
* **Deformable attention**: Reduces compute by attending to sparse sampled points instead of full dense attention.

---

## Architecture

The model maintains a BEV feature grid that is progressively refined using transformer attention.

1. **Input**: Multi-view camera features from a backbone.
2. **Spatial Cross-Attention**:

   * Each BEV query projects into camera views using known calibration.
   * It samples relevant image features via deformable attention.
   * This aggregates multi-view spatial context into BEV space.
3. **Temporal Self-Attention**:

   * Current BEV queries attend to previous BEV features.
   * This propagates motion and occlusion-aware information over time.
4. **Output Heads**:

   * BEV features are used for 3D object detection and map segmentation.

Key shift: instead of explicitly lifting 2D → 3D via depth, the model learns to attend to the right image regions to build BEV implicitly.

---

## What I Learned

BEVFormer shows that geometry does not need to be explicitly predicted (via depth) to build a 3D representation.
Instead, geometry can be implicitly learned through attention guided by camera calibration, which is powerful but computationally heavy.

Also, temporal BEV memory is a very clean way to introduce motion reasoning without explicit tracking modules.

---

## Limitations

* **Deformable attention inefficiency**: Irregular memory access patterns make it less hardware-friendly for deployment.
* **Grid resolution bottleneck**: BEV accuracy is limited by spatial discretization.
* **High compute cost**: Multi-view + temporal attention is expensive.
* **Implicit geometry learning**: Less interpretable and potentially less robust than explicit depth-based methods.
* **Temporal drift risk**: Errors in BEV memory can accumulate over time.

---

## Connections

Related papers:

* UniAD — unified autonomous driving model that extends BEV into perception, prediction, and planning.
* VAD — vectorized autonomous driving focusing on structured scene representations and planning.
* BEVDet — camera-only BEV detection using explicit depth lifting.
* BEVDepth — improves BEVDet with stronger depth supervision.

---

## Open Questions

* How much of BEVFormer’s performance comes from learned attention vs explicit geometric reasoning?
* Can BEV memory be stabilized over long time horizons to reduce drift?
* Is deformable attention fundamentally necessary, or can structured attention replace it?
* How does BEV grid resolution impact small object detection?
* Can radar or LiDAR fusion improve robustness while keeping the same BEV framework?
