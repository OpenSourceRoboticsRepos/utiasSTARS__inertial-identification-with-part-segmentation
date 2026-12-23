# CLAUDE.md

Code and data of "The Sum of Its Parts: Visual Part Segmentation for Inertial Parameter Identification of Manipulated Objects" (ICRA 2023). Two independent Python programs and one dataset of 20 workshop tools.

## Layout

- `warm-started-part-segmentation/`: point cloud to labelled tetrahedra. `Supervoxels_and_HTC.py` (entry point, all 20 objects) uses `SupervoxelSegmentation.py` (initial clustering, 50 supervoxels), `VolumeReconstruction.py` (ball pivoting with PyMeshLab, then the TetGen executable) and `HierarchicalTetClustering.py` (HTC; level 2 of the tree gives at most four parts). Output: `workshop_tools/output_segmentations/<object>/<object>.ply`.
- `inertial-parameters-identification/`: `RunExperiments.py` (20 objects, 4 noise levels, HPS/OLS/GEO = 240 executions, writes `Experiments/results.pkl`), `AnalyzeExperiments.py` (Table IV), `InertialParametersEstimation.py` (estimator set-up and error metrics), `DataLoader.py`, `KinoDynamicLoader.py` (records and noise; imports ROS only for real-robot recording).
- `data/`: dataset (meshes, labelled point clouds, inertia), `Simulations/*.pkl` (1000 records at 100 Hz per object), `Segmentations/` (the authors' results, input of the identification).

Both programs use paths relative to their own folder.

## Dependencies that matter

- Open3D 0.13.0 (tensor point clouds with the attribute `points`; renamed in 0.14), hence Python 3.8.
- PyMeshLab 2021.10 (filter names changed in 2022.2).
- `with_respect_to`: the PyPI wheels hold no Python module; compile it from the source package. The code expects a database `trajsim` with the pose of `tcp` in `ft-sensor`, which is not in the repository; the recorded data show that it is the identity.
- MOSEK is commercial; `docker/stubs/mosek.py` redirects the calls to Clarabel.

## Docker

- `docker build -t inertial-parts:demo .` then `docker run --rm inertial-parts:demo` (CPU only).
- `docker/run_demo.sh`: segmentation with and without initial clustering, identification with the stored and with the new segmentations, comparison with Tables I, II and IV. `SEEDS=<n>` repeats the identification, `OUT_DIR=<folder>` keeps the results.
- `docker/demo/`: `segment.py`, `identify.py` (options `--noise paper`, `--algorithms`, `--seed`), `evaluate.py`.
- `docker/stubs/`: stand-ins for `mosek`, `rospy`, `rosgraph`, `geometry_msgs`.
- The authors' programs run in scratch copies; no tracked file is changed.
