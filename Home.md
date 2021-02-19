Welcome to the CapsaicinProject wiki!

The CapsaicinProject repository contains all code used in study NCT02551029 (fMRI and Visceral Perception Upon Capsaicin Infusion). All code is MATLAB based and uses various toolboxes, which are specified as software requirements in the code itself.

Code includes:

- Realignment of multi-echo fMRI data. This is a SPM oriented script that estimates motion parameters on ET1 images, after which the same transformations are applied to all (in this case three) echoes.
- 