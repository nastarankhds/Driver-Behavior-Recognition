# Driver Behavior Recognition

This repository documents my published research on driver behavior recognition. It contains paper information and a summary; it does not include the publisher's article PDF, implementation code, or datasets.

## Publication

### A Semi-supervised Approach for Car-following Driver Behavior Recognition

**Authors:** Nastaran Khoshnood Sarabi and Cornelia Lex  
**Venue:** 2026 IEEE 103rd Vehicular Technology Conference (VTC2026-Spring)  
**Location and dates:** Nice, France, 9–12 June 2026  
**DOI:** [10.1109/VTC2026-Spring68026.2026.11757702](https://doi.org/10.1109/VTC2026-Spring68026.2026.11757702)

This paper presents a semi-supervised method for recognizing car-following driver behavior while reducing the amount of manually labeled data required. Interpretable rules based on trajectory and headway variables provide initial weak labels. Confidence-filtered pseudo-labeling expands the labeled set, and an LSTM models behavior over sequences. The method is evaluated on the highD dataset for aggressive, normal, and defensive behavior and compared with a Gaussian Mixture Model and a fully supervised LSTM. The IEEE abstract reports average accuracies above 90% for the semi-supervised approach.

- [IEEE Xplore publication record](https://ieeexplore.ieee.org/document/11757702)
- [Paper notes, overview, and full citation](./papers/car-following-driver-behavior-recognition/README.md)

The publisher-hosted PDF is available through IEEE Xplore. Please follow the publisher's access and reuse terms.
