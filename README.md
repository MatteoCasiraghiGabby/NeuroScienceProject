# Depth cues in mouse visual cortex

**Computational neuroscience · May 2024**

In [Figure 1 of the report](https://drive.google.com/file/d/1Z_YzDlGFr8wImfHQOVmjKhTSzLEcBNBz/view), a white bird appears closer than the sky behind it. Both are on the same flat screen. **Can spikes in a mouse's visual cortex reveal those depth cues?**

The [notebook](neuro.ipynb) pairs recordings from the Allen Brain Observatory with depth maps from [MiDaS](https://github.com/isl-org/MiDaS), a computer vision model. For each photograph, a linear model uses the firing rates of 75 selected units to predict the relative depth that MiDaS assigns to one patch.

The regression in the report explained little of the variation in depth scores. Even a close match could reflect sensitivity to the contrast between feathers and sky. The experiment leaves open whether the mouse perceived depth.

## Explore the experiment

- [Follow one image](GUIDE.md#from-an-image-to-a-prediction) from the recording to the regression.
- [Recover a spike count](GUIDE.md#check-one-recording-offline) from the saved tables with Python 3. No data download required.

[Research report](https://drive.google.com/file/d/1Z_YzDlGFr8wImfHQOVmjKhTSzLEcBNBz/view) · [Original repository](https://github.com/riccardoalberghi/NeuroScienceProject/tree/afdbf13bd005c70af6b1f14bae8e11485f9f1717)
