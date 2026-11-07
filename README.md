# VectorMark

Official repository for the **NeurIPS 2026** paper:

**Beyond Bit Matching: Orthogonal Watermarks for Collusion-Resistant Image Fingerprinting**

Zhakshylyk Nurlanov, Tobias Weißberg, Florian Bernard  
University of Bonn & Lamarr Institute

[NeurIPS](https://nips.cc/virtual/2026/loc/sydney/poster/148565) | [OpenReview](https://openreview.net/forum?id=wwfGrsZBIz)

🚧 Code and pretrained models coming soon.


## Overview

<p align="center">
  <img
    src="assets/teaser.png"
    alt="VectorMark preserves evidence of multiple image fingerprints after differently marked copies are averaged."
    width="950"
  />
</p>

VectorMark embeds a different, nearly invisible fingerprint into each
recipient's copy of an image. It is designed to identify the contributing
recipients even when several differently marked copies are combined.

Instead of decoding the combined watermark into a single bit string,
VectorMark searches for multiple near-orthogonal vector fingerprints using
continuous similarity scores. A neural encoder and extractor are trained
to preserve this evidence under image transformations and collusion.

In a tested averaging scenario, VectorMark recovered all 10 contributors
and no additional identities in **98.0% of cases** when searching a registry
of **one million identities**, at a nominal 1% family-wise error budget.


## Citation

Please cite our paper when using this work:

```bibtex
@inproceedings{nurlanov2026vectormark,
  title     = {Beyond Bit Matching: Orthogonal Watermarks for Collusion-Resistant Image Fingerprinting},
  author    = {Nurlanov, Zhakshylyk and Wei{\ss}berg, Tobias and Bernard, Florian},
  booktitle = {Advances in Neural Information Processing Systems},
  year      = {2026},
  url       = {https://openreview.net/forum?id=wwfGrsZBIz}
}
```

## License

Original repository code is licensed under the [MIT License](LICENSE).
Third-party code, datasets, and other assets retain their respective licenses.

## Responsible use

VectorMark provides probabilistic evidence for image provenance and leak
investigation. It does not provide standalone
proof of wrongdoing. See the paper for the evaluated threat models and limitations.

## Acknowledgments

This work is supported by the ERC starting grant no. 101160648 (Harmony).