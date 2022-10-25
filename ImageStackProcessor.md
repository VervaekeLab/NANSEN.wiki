`nansen.stack.ImageStackProcessor` is an abstract superclass for algorithms that will run on an `ImageStack` object. It is especially useful for `ImageStacks` that are very large and may not fit in the computer's memory.

The `ImageStackProcessor` provides functionality for splitting an `ImageStack` (typically in the time dimension) in multiple parts and running the processing on each part in sequence. Furthermore, if an `ImageStack` has multiple channels and/or planes, the iteration mode over these dimensions can be configured in a flexible manner. For example, it is possible to iterate over individual channels, run the processing on multiple channels simultaneously or to treat one channel as a reference channel and apply the results to the remaining channels.

The class is designed so that algorithms can be restarted and skip over data that have already been processed (useful in cases where a matlab- or a system-error interrupts a time-consumpin process). It is also possible to rerun the method on a specified set of parts.

Some implementations (subclasses) in NANSEN include:
* `nansen.processing.MotionCorrection` Abstract class for running motion correction on two photon recordings
* `nansen.processing.RoiSegmentation` Abstract class for running auto detection of ROIs on two photon recordings
* `nansen.stack.processor.TemporalDownsampler` Class for temporally downsampling of an `ImageStack`
* `nansen.wrapper.flowreg.Processor` Class for running [Flow-Registration](https://github.com/phflot/flow_registration) (motion correction)
* `nansen.wrapper.normcorre.Processor` Class for running [NoRMCorre](https://github.com/flatironinstitute/NoRMCorre) (motion correction)
* `nansen.wrapper.extract.Processor` Class for running [EXTRACT](https://github.com/schnitzer-lab/EXTRACT-public) (roi segmentation)

## Diagram showing the hierarchy of classes

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/17237719/197884155-540ed337-4326-4239-9305-8a51df5773b0.png">
  <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/17237719/197883977-fcf70240-b460-4b3f-87b3-ae1c4430ee38.png">
  <img alt="Class diagram with hierarchy." src="https://user-images.githubusercontent.com/17237719/197883977-fcf70240-b460-4b3f-87b3-ae1c4430ee38.png" width="600">
</picture>



