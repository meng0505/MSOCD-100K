# MSOCD-100K

**Beyond Shared Labels: A Dataset and Framework for SAR–Optical Object-Level Change Detection**

## Overview

Aircraft and ships may change position between synthetic aperture radar (SAR) and optical acquisitions. Most joint SAR–optical detectors use a single set of labels for both images. These labels do not indicate whether an object is discernible in both observations or in only one. Object-level change detection addresses this problem by jointly predicting the location, category, and observation state of each object.

We introduce **MSOCD-100K**, a dataset for SAR–optical object-level change detection at airports and ports. To our knowledge, it is the first dataset for this task to cover both aircraft and ships. It contains **17,776 pairs of image patches** and **94,739 oriented bounding boxes** corresponding to **64,230 joint instances**.

## Data acquisition and annotation

MSOCD-100K comprises 140 pairs of SAR and optical scenes from airports and ports around the world. The SAR images come primarily from GF-3 and Umbra, and the optical images from Jilin-1 and Google Earth. Spatial resolutions range from 0.25 to 1 m, and the time between acquisitions ranges from 0 to 30 days.

We annotate aircraft and ships in each optical image and transfer their oriented bounding boxes to the corresponding SAR image. We check each correspondence against the object category, position, size, and orientation. We then remove transferred boxes that have no SAR counterpart and add annotations for objects discernible only in SAR.

![Construction pipeline of MSOCD-100K](annotation.png)

*Figure 1. Oriented box annotation, cross-modal object association, and paired patch extraction.*

## Object states

Each joint instance has an oriented bounding box, an object category, and one of three observation states. We count a pair of corresponding annotations as one S&O instance. Objects without a counterpart remain separate instances, even when their boxes partially overlap.

| State | Definition | Aircraft | Ships | Total |
| :--- | :--- | ---: | ---: | ---: |
| S&O | Spatially corresponding objects in both observations | 8,944 | 21,565 | 30,509 |
| S-only | An object in SAR with no optical counterpart | 5,235 | 8,829 | 14,064 |
| O-only | An object in the optical image with no SAR counterpart | 7,154 | 12,503 | 19,657 |
| **Total** | | **21,333** | **42,897** | **64,230** |

![Geographic coverage and distributions of object states, sizes, orientations, and instance counts](statistics.png)

*Figure 2. Geographic distribution of airports and ports, object states by category, relative box area, orientation, and object density.*

## Dataset splits

We extract paired 512 × 512 pixel patches with a stride of 256 pixels. We split the dataset by airport or port, keeping all acquisitions and patches from the same site in the same split.

| Split | Scene pairs | Patch pairs |
| :--- | ---: | ---: |
| Training | 84 | 10,681 |
| Validation | 14 | 1,782 |
| Test | 42 | 5,313 |
| **Total** | **140** | **17,776** |

## AssoCD

We propose **AssoCD**, an association-aware framework for SAR–optical object-level change detection. Mutual Spectral Modulation reduces differences between SAR and optical features. Reference-Guided Token Aggregation uses a shared field of local relation weights to aggregate complementary features in both directions while preserving cues specific to either observation. During training, Association-Guided Prior Learning uses optical priors from S&O instances to help distinguish objects from the background in SAR imagery without increasing inference cost.

On MSOCD-100K, AssoCD achieves **37.13% average precision (AP)**, outperforming CICD and CMOCD by 4.79 and 2.58 percentage points, respectively.

## Data availability

We will release MSOCD-100K through this repository upon acceptance of the paper.
