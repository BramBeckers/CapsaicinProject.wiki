Welcome to the CapsaicinProject wiki!

The CapsaicinProject repository contains all code used in study NCT02551029 (fMRI and Visceral Perception Upon Capsaicin Infusion). All code is MATLAB based and uses various toolboxes, which are specified as software requirements in the code itself.

Code includes:

- Splitfile script for creating seperate 4D niftii files for each echo time.
- Realignment of multi-echo fMRI data. This is an SPM oriented script that estimates motion parameters on ET1 images, after which the same transformations are applied to all (in this case three) echoes.
- VAS scoring script, to be used with Psychtoolbox and external joystick for recording responses.
- SPM-oriented first-level analysis script for pseudo-block pharmacological design.
- SPM-oriented second-level analysis script, effect of interest: condition*time interaction effect.
- Processing scripts for physiolocal recording logs, based on Siemens VB input (ie .resp and .puls logs).