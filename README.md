# 3D Spatial Transcriptomics Benchmarking Framework

A unified framework for comparing baseline methods for 3D spatial transcriptomics reconstruction. This framework provides consistent evaluation across four diverse approaches, enabling fair comparison of reconstruction quality, computational efficiency, and biological preservation.

## Overview

This framework benchmarks **four baseline methods** for reconstructing 3D spatial transcriptomics from sparse 2D sections:

- **Local Averaging (KNN)** - Simple k-nearest-neighbor interpolation with multiple pooling strategies (mean, weighted, median, etc.)
- **isoST** - Continuous field modeling using stochastic differential equations (SDEs) and graph neural networks
- **SpatialZ** - Slice-based interpolation and synthesis with synthetic slice generation
- **MORPHE** - Two-stage diffusion-based tissue generation with graph embeddings

All methods are evaluated on the same train/validation splits with comprehensive metrics including gene expression accuracy, distribution diagnostics, embedding quality, and spatial structure preservation.

## Quick Start

### Prerequisites

- Python 3.9+ with PyTorch, scanpy, numpy, pandas, scikit-learn
- ABC Atlas cache directory (for Zhuang-ABCA-1 dataset)
- GPU recommended for isoST, SpatialZ, MORPHE (CPU fallback available but slow)

### Running All Benchmarks

The simplest way to run all methods with consistent evaluation:

```bash
cd /mnt/ic_u1183_mlbio_scratch/yistyu/3D_benchmarking_autonomous

python autonomous_pipeline/run_all_benchmarks.py \
  --cache_dir /path/to/abc_atlas_cache \
  --dataset_id Zhuang-ABCA-1 \
  --methods local_avg isost spatialz morphe \
  --ratios 0.2 0.4 \
  --downsampling 0.1
```

This will:
1. Run all four methods with 20% and 40% validation section ratios
2. Use 10% of cells for faster testing
3. Generate predictions and comprehensive metrics
4. Create unified evaluation summary

### Running Individual Methods

#### Local Averaging (KNN)

Fast baseline requiring no training. Tests multiple k values and pooling strategies.

```bash
python run_baseline_local_avg.py \
  --cache_dir /path/to/abc_atlas_cache \
  --dataset_id Zhuang-ABCA-1 \
  --val_section_ratio 0.2 \
  --downsampling 0.1 \
  --out_dir results/local_avg \
  --k_values 5 10 20 \
  --pooling_methods mean weighted median
```

#### isoST

SDE-based continuous field model. Works in PC-space for efficiency.

```bash
python run_baseline_isost_single.py \
  --ratio 0.2 \
  --atlas_cache /path/to/abc_atlas_cache \
  --dataset_id Zhuang-ABCA-1 \
  --downsampling 0.1 \
  --experiments_root results/isost/experiments \
  --results_root results/isost
```

#### SpatialZ

Slice interpolation and synthesis model.

```bash
python run_baseline_spatialz_single.py \
  --ratio 0.2 \
  --atlas_cache /path/to/abc_atlas_cache \
  --dataset_id Zhuang-ABCA-1 \
  --downsampling 0.1 \
  --gpu 0 \
  --out_root results/spatialz
```

#### MORPHE

Two-stage diffusion pipeline (requires external execution):

```bash
# Step 1: Prepare MORPHE input CSVs
python run_baseline_morphe.py \
  --ratio 0.2 \
  --cache_dir /path/to/abc_atlas_cache \
  --dataset_id Zhuang-ABCA-1 \
  --mode prepare_only \
  --out_root results/morphe

# Step 2: Run MORPHE externally (see MORPHE/README.md for details)
# This involves training the diffusion model and generating predictions

# Step 3: Ingest predictions for evaluation
python run_baseline_morphe.py \
  --ratio 0.2 \
  --cache_dir /path/to/abc_atlas_cache \
  --dataset_id Zhuang-ABCA-1 \
  --mode external_prediction_npz \
  --external_prediction_npz /path/to/morphe_predictions.npz \
  --out_root results/morphe
```

### Evaluating Existing Results

To re-run evaluation on existing predictions without retraining:

```bash
python autonomous_pipeline/run_all_benchmarks.py \
  --cache_dir /path/to/abc_atlas_cache \
  --dataset_id Zhuang-ABCA-1 \
  --skip_run
```

Or evaluate specific methods directly:

```bash
python autonomous_pipeline/evaluate_predictions.py \
  --cache_dir /path/to/abc_atlas_cache \
  --dataset_id Zhuang-ABCA-1 \
  --method_root results/autonomous_pipeline/local_avg results/autonomous_pipeline/isost \
  --output_csv results/unified_comparison.csv
```

## Project Structure

```
3D_benchmarking_autonomous/
├── README.md                          # This file - quick start guide
├── USAGE_EXAMPLES.md                  # Common workflow examples
├── METHODS.md                         # Detailed method descriptions
├── EVALUATION.md                      # Comprehensive metrics documentation
├── AUTONOMOUS_PIPELINE.md             # Technical pipeline implementation details
│
├── autonomous_pipeline/               # Main orchestration & evaluation
│   ├── run_all_benchmarks.py         # Central runner for all methods
│   ├── evaluate_predictions.py       # Unified evaluation across methods
│   ├── extended_metrics.py           # Advanced metrics computation
│   ├── stepwise_full_evaluation.py   # Comprehensive evaluation pipeline
│   ├── plot_nature_style_comparison.py  # Publication-quality figures
│   └── [other scripts]               # Additional analysis and visualization
│
├── run_baseline_*.py                  # Per-method entry scripts (5 files)
│   ├── run_baseline_local_avg.py     # KNN baseline runner
│   ├── run_baseline_isost_single.py  # isoST single-ratio runner
│   ├── run_baseline_spatialz_single.py  # SpatialZ single-ratio runner
│   └── run_baseline_morphe.py        # MORPHE adapter (prepare + ingest)
│
├── MORPHE/                            # Diffusion-based generation baseline
│   ├── README.md                      # MORPHE-specific documentation
│   └── [MORPHE codebase]             # Original MORPHE implementation
├── isoST/                             # SDE-based interpolation baseline
│   ├── README.md                      # isoST-specific documentation
│   └── [isoST codebase]              # Original isoST implementation
├── SpatialZ/                          # Slice synthesis baseline
│   ├── README.md                      # SpatialZ-specific documentation
│   └── [SpatialZ codebase]           # Original SpatialZ implementation
│
├── utils/                             # Shared utilities
│   ├── abc_loader.py                  # ABC Atlas data loading
│   ├── dataset.py                     # Train/val split logic
│   ├── simple_baseline.py             # KNN implementation
│   ├── evaluation.py                  # Legacy metrics computation
│   └── synthetic_loader.py            # Synthetic dataset loading
│
├── results/                           # Benchmark outputs (large directory)
│   └── autonomous_pipeline/
│       ├── local_avg/
│       ├── isost/
│       ├── spatialz/
│       ├── morphe/
│       └── unified_eval/              # Cross-method comparison
│
└── archive/                           # Legacy notebooks (historical reference)
    ├── README_ARCHIVE.md              # Explains archived content
    └── root_notebooks/                # Early exploratory notebooks
```

## Output Structure

Each method run produces a `valratio_{ratio}/` directory containing:

### Predictions
- `prediction.pkl` - Python pickle with dict containing:
  - `y_pred`: [n_val_cells, n_genes] predicted gene expression
  - `y_true`: [n_val_cells, n_genes] ground truth expression
  - `coords_val`: [n_val_cells, 3] spatial coordinates (x, y, z)
  - `section_ids_val`: [n_val_cells] section identifiers

### Metrics CSVs
- `legacy_gene_metrics.csv` - Per-gene MAE, MSE, RMSE, R², Pearson, Spearman
- `full_reconstruction_metrics.csv` - Comprehensive gene-level metrics
- `full_overall_metrics.csv` - Aggregate statistics across all genes
- `full_cell_metrics.csv` - Per-cell reconstruction quality
- `spatialz_distribution_metrics.csv` - SpatialZ-specific (8 distribution diagnostics)
- `isost_density_metrics.csv` - isoST-specific (density artifact summary)
- `morphe_map_metrics.csv` - MORPHE-specific (RGB/type map quality)

### Embedding & Spatial Analysis
- `umap_embedding_points.csv` - UMAP coordinates for GT and predicted cells
- `umap_mixing_summary.csv` - GT/Pred mixing diagnostics
- `morans_i_by_section_gene.csv` - Per-gene spatial autocorrelation by section
- `morans_i_section_correlation.csv` - Correlation of GT vs Pred Moran's I

### Visualizations
- `umap_domain_mixing.png` - UMAP scatter colored by domain (GT vs Pred)
- `umap_sections_top12.png` - UMAP colored by section (top 12 sections)
- `full_pixel_*.png` - Pixelized spatial reconstruction comparisons

### Unified Summary
Cross-method comparison results in:
```
results/autonomous_pipeline/unified_eval/unified_eval_summary.csv
```

## Configuration

### Common Parameters

- `--cache_dir` - ABC Atlas cache directory (required)
- `--dataset_id` - Dataset identifier (default: `Zhuang-ABCA-1`)
- `--ratios` - Validation section ratios to test (e.g., `0.1 0.2 0.4 0.8`)
- `--downsampling` - Cell downsampling fraction (default: `1.0` = all cells)
- `--n_hvg` - Number of highly variable genes (optional, default: use all genes)
- `--raw_or_log` - Gene expression format: `raw` or `log` (default: `log`)

### Local Averaging Specific

- `--k_values` - List of k values for KNN (default: `3 5 10 20 50`)
- `--pooling_methods` - Pooling strategies (default: `mean weighted median`)
  - Available: mean, weighted, median, max, min, exp_weighted, softmax_weighted

### isoST Specific

- `--n_pcs` - Number of PCA components for PC-space (default: `50`)
- Works in PC-space for computational efficiency

### SpatialZ Specific

- `--gpu` - GPU device ID (use `-1` for CPU)
- `--nb_iter_max` - Maximum iterations (default: `1000`)
- `--k_sam` - KNN parameter for sampling (default: `10`)

### MORPHE Specific

- `--mode` - Either `prepare_only` or `external_prediction_npz`
- `--external_prediction_npz` - Path to MORPHE predictions (when mode=external_prediction_npz)
- NPZ must contain `Y_pred` [n_val_cells, n_genes]
- Optional: `morphe_true_rgb`, `morphe_pred_rgb`, `morphe_true_type`, `morphe_pred_type` for map metrics

## Method Documentation

See [METHODS.md](METHODS.md) for detailed descriptions of each baseline:
- Algorithm details and mathematical formulation
- When to use each method
- Parameter tuning guidance
- Computational requirements (memory, GPU, runtime)
- Strengths and weaknesses
- Citations and references

## Evaluation Metrics

See [EVALUATION.md](EVALUATION.md) for comprehensive metrics documentation:
- **Legacy metrics**: MAE, MSE, RMSE, R², Pearson correlation, Spearman correlation
- **Extended metrics**:
  - SpatialZ: 8 distribution diagnostics (expression, gene detection, correlations, Wasserstein distances)
  - isoST: Density artifact detection from voxel volumes
  - MORPHE: 5 map quality metrics (RGB centroid, KMeans composition, density, spatial structure, cell type)
- **Embedding metrics**: UMAP/PCA mixing diagnostics
- **Spatial metrics**: Moran's I spatial autocorrelation (per-section, per-gene)
- How to interpret each metric (higher/lower is better, typical ranges)

## Common Workflows

See [USAGE_EXAMPLES.md](USAGE_EXAMPLES.md) for detailed examples:
- Running single method on single ratio
- Running all methods with multiple ratios
- Parallel execution on multiple GPUs
- Evaluation-only on existing results
- Working with downsampled data (fast testing)
- Using highly variable genes only
- Interpreting unified_eval_summary.csv
- Comparing multiple benchmark runs
- Working with synthetic datasets

## Troubleshooting

### "abc_atlas_access module not found"
Install the ABC Atlas access library:
```bash
pip install abc-atlas-access
```

### "No GPU available" for isoST/SpatialZ/MORPHE
These methods are GPU-accelerated but will fall back to CPU (much slower). Options:
- Use `--gpu -1` to explicitly force CPU mode
- Check GPU availability with `nvidia-smi`
- Use smaller `--downsampling` values for faster CPU execution

### "Not enough sections for fixed split"
The dataset doesn't have enough sections for the requested validation ratio. Solutions:
- Reduce `--ratios` values (e.g., use `0.1 0.2` instead of `0.4 0.8`)
- Use a dataset with more sections
- Check available sections with ABC Atlas viewer

### Large memory usage
For memory-constrained systems:
- Use `--downsampling 0.1` to process only 10% of cells
- Use `--n_hvg 2000` to limit to highly variable genes
- Run methods sequentially instead of in parallel

### MORPHE two-stage workflow confusion
MORPHE requires external execution between preparation and evaluation:
1. `prepare_only` mode creates input CSVs
2. Run MORPHE training and inference externally (see [MORPHE/README.md](MORPHE/README.md))
3. `external_prediction_npz` mode ingests predictions for evaluation

See [AUTONOMOUS_PIPELINE.md](AUTONOMOUS_PIPELINE.md) for detailed technical documentation.

### Import errors from reference project
Some scripts try to import from `3D-Whole-Tissue-Generation-refacted` for advanced evaluation functions. If unavailable, these are gracefully skipped and only legacy metrics are computed.

## Further Documentation

- **[USAGE_EXAMPLES.md](USAGE_EXAMPLES.md)** - Common workflow patterns with copy-paste examples
- **[METHODS.md](METHODS.md)** - Detailed baseline method descriptions and comparisons
- **[EVALUATION.md](EVALUATION.md)** - Comprehensive metrics reference and interpretation guide
- **[AUTONOMOUS_PIPELINE.md](AUTONOMOUS_PIPELINE.md)** - Technical implementation details
- **[MORPHE/README.md](MORPHE/README.md)** - MORPHE-specific documentation
- **[isoST/README.md](isoST/README.md)** - isoST-specific documentation
- **[SpatialZ/README.md](SpatialZ/README.md)** - SpatialZ-specific documentation
- **[archive/README_ARCHIVE.md](archive/README_ARCHIVE.md)** - Information about archived notebooks

## Citation

If you use this benchmarking framework, please cite the original method papers:
- **isoST**: [Add citation]
- **SpatialZ**: [Add citation]
- **MORPHE**: [Add citation]

## Support

For issues or questions:
1. Check the troubleshooting section above
2. Review method-specific documentation in subdirectories
3. Examine example runs in `results/` directory
# 3D-imputation-benchmarks
