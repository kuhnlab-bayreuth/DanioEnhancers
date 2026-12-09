# DanioEnhancers

[![DOI](https://img.shields.io/badge/DOI-pending-lightgrey)](#)  <!-- replace on acceptance -->

Code accompanying **"Cas13-mediated knockdown of enhancer RNAs uncovers their direct role in zebrafish development"** (Keß et al.).

## Contents

| File | Description |
|---|---|
| `TSScall_float.py` | Modified version of [TSScall](https://github.com/lavenderca/TSScall) that accepts non-integer (e.g. RPM-normalized) coverage values |

## Why this modification?

TSScall expects integer read counts. Our capped small-RNA-seq coverage was
RPM-normalized and multimapper-corrected, so values are fractional. Unmodified,
TSScall (i) truncates `--set_read_threshold 0.4` to `0`, which silently
switches the run to FDR mode, and (ii) reads bedgraph values as strings, which
fails under Python 3.

## What changed (3 lines)

| Line | Original | Modified |
|---|---|---|
| 163 | `int(self.set_read_threshold)` | `float(self.set_read_threshold)` |
| 167 | `... = int(self.set_read_threshold)` | `... = float(self.set_read_threshold)` |
| 297 | `'reads': reads` | `'reads': float(reads)` |

Everything else, including usage, parameters, input requirements and output
format, is identical to the original TSSCall algorithm. Please refer to the
[original repository](https://github.com/lavenderca/TSScall) for details.

## Important: set the read threshold manually

TSScall's FDR modes (`--fdr`, `--false_positives`) model raw integer counts with
a Poisson distribution and are **not valid for normalized input**. Always use
`--set_read_threshold` with normalized data.


## Example (parameters used in the study)

    python3 TSScall_float.py \
      -a annotation.gtf \
      --detail_file 8hpf_detail.txt \
      --set_read_threshold 0.40649 \
      --annotation_search_window 750 \
      --annotation_join_distance 200 \
      --utss_search_window 250 \
      --utss_filter_size 750 \
      8hpf_fw.bedgraph 8hpf_rv.bedgraph chrom.sizes 8hpf_TSScalled.bed

Thresholds used in this study: 8hpf 0.40649, 24hpf 0.49683, 48hpf 0.37315.

## Citation

If you use this code, please cite the study above and the original TSScall publication.

## License

Released under the same license as upstream TSScall (see `LICENSE`).
Original code by Christopher Lavender (NIEHS); modifications by Andreas Pittroff.
