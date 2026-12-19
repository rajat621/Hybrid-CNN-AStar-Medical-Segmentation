# Hybrid CNN + A* Medical Image Segmentation

Academic computer vision research prototypes exploring neural cost maps, graph-search boundary tracing and post-processing for medical image segmentation.

## Start here
- [CHAOS multi-organ experiment](chaos_organ_segmentation.ipynb): segmentation with PyTorch, A* refinement and metric calculation.
- [OCT experiment](oct_unsupervised_segmentation.ipynb): unsupervised multiscale cost learning with EfficientNet features and A* layer tracing.
- [Experiment log](segmentation_experiments.ipynb): sanitized historical variants, including SHAP explorations. This is not one sequential runnable pipeline.

## Technical approach
- Image loading and preprocessing with NumPy, OpenCV and PyTorch data loaders.
- CNN feature extraction and learned cost predictions.
- A* path search using image/cost-map information and boundary heuristics.
- Mask refinement and visualization; Dice, IoU, precision and recall in the supervised experiment.

## Reproduce
Use a GPU-enabled Kaggle or Jupyter environment. Follow the configuration in the chosen notebook: set the dataset root, input sample and output/checkpoint directories. Install the required packages for that experiment (PyTorch, NumPy, OpenCV, scipy, matplotlib, scikit-learn, tqdm; OCT additionally uses timm and albumentations). Install optional SHAP only for the relevant exploratory cells.

The original code expects dataset structures available in the research environment. Datasets, checkpoints and embedded images are intentionally omitted; obtain only the datasets you are authorized to use. No evaluation numbers are reported without the original data and a validated rerun.

## Limitations
Multiple research variants in the historical notebook are not interchangeable. A* boundary quality depends on learned costs and seeds; slice-level splits may leak information across patients. These prototypes are educational, not clinically validated. Patient-level separation, external validation and comparative baselines are needed before claiming robust medical performance.
