# FireSIG-Net: Fire Spectral-Index Gating Network
## Spectral-Index Gating and Semi-Automated Label Generation for Bi-Temporal Burned Area Segmentation from Sentinel-2 and PlanetScope Imagery
Junho In, Manik Das Adhikari, Sang-Guk Yum, Minsoo Park∗
\* : Corresponding Author


## Abstract
As wildfires grow in frequency and scale, rapid and accurate mapping of burned areas has become central to damage assessment and the allocation of recovery resources.
In environments such as Korea, however, where small fires frequently occur in complex terrain, no high-resolution burned area dataset is available for training, and background disturbances that are spectrally similar to burned areas, such as bareland, croplands, and shadows, together with fragmented boundaries, hinder accurate identification. This study addresses these challenges on both the dataset and model sides.
Specifically, we constructed a dataset of 26 Korean wildfire events from 2017 to 2025 through a semi-automatic labeling procedure that combines official Korea Forest Service statistics with Sentinel-2 and PlanetScope imagery, and confirmed its reliability against 25 cm aerial orthophotos.
We propose the Fire Spectral-Index Gating Network (FireSIG-Net), which processes pre- and post-fire images with pseudo-Siamese encoders and injects spectral indices as gates inside the decoder alongside multi-scale fusion.
FireSIG-Net achieved a scene-averaged mean intersection over union (mIoU) of 0.929, outperforming both generic segmentation models and wildfire-specific models and improving mIoU by 0.028 over the best-performing prior model while attaining high precision and recall simultaneously.
Ablation experiments showed that the multi-scale fusion and the spectral index gate act complementarily.
The labeling procedure relies solely on satellite data and official burned-area statistics and can be extended to other regions with similar wildfire environments, and embedding the physically established spectral response of burning into the architecture offers a practical solution under limited regional data.


## System Requirements
All experiments were conducted under the following hardware and software configuration:

### Hardware Environment
* Workstation: 
* CPU: 
* Memory:
* GPU: 
* Storage: 
* Operating System:
### Software Environment
* Python: 
* PyTorch:
* TensorFlow: 
* scikit-learn:

## 1. Preparation
Coming soon

## 2. Dataset
Coming soon

## 3. Training
Coming soon

## 4. Evaluation
Coming soon

## 5. Citation
Coming soon
