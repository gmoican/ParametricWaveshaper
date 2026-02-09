# Parametric Waveshaper

This is a VST3/AU waveshaper plugin made with [JUCE](https://juce.com/). The sole purpose of this plugin is to showcase and test the performance of my `ParametricWaveshaper` class in [punk_dsp](https://github.com/gmoican/punk_dsp).

Shoutout to [THM Studio](https://thmstudio.com/blog/how-i-made-a-guitar-amp-plugin/) for his blog post; I am mostly copying his work.

[![ParametricWaveshaper](https://github.com/gmoican/ParametricWaveshaper/actions/workflows/build.yml/badge.svg)](https://github.com/gmoican/ParametricWaveshaper/actions/workflows/build.yml)

![DemoImage](docs/demo.png)

## Introduction

The `ParametricWaveshaper` class implements a waveshaping algorithm characterized by a single parameter. In this repo, the `parameter` can be manipulated as a plugin parameter; check out [this repo](https://github.com/gmoican/PEWaveshaper) for an implementation where the `parameter` is adjusted by an envelope follower.

Check out the following picture to see the visual representation of how the `parameter` affects the waveshaping function:

![](docs/waveshaper_function.png)

## Features

- **Flexible processing**: Process individual samples or entire audio buffers.
- **Configurable parameters**:
    - `drive`: Input gain, modifies the waveshaper behaviour.
    - `outGain`: Output gain, intended to be used for compensating the volume difference.
    - `parameter`: Modifies the waveshaping function.
    - `biasPre`: Bias introduced before applying `drive`, modifies the DC offset for asymmetric shaping.
    - `biasPost`: Bias introduced after applying `drive`, modifies the DC offset for asymmetric shaping.
    - `mix`: Blends the unprocessed and processed signals together.

## Usage examples

```cpp
// --- PluginProcessor.h ---
#include "punk_dsp/punk_dsp.h"

class PluginProcessor : public juce::AudioProcessor
{
public:
    /* Your processor public stuff
     * ...
     */
private:
    /* Your processor private stuff
     * ...
     */
    punk_dsp::ParametricWaveshaper waveshaper;
};

// --- PluginProcessor.cpp ---
void PluginProcessor::updateParameters()
{
    // Your code...

    waveshaper.setDrive( newDrive );      	// Make sure this values are in linear range
    waveshaper.setOutGain( newOutGain );    // Make sure this values are in linear range
    waveshaper.setParam( newParam );        // Between -1.0 and 1.0
    waveshaper.setBiasPre( newBias );  		// Between -1.0 and 1.0
    waveshaper.setBiasPost( newBias );    	// Between -1.0 and 1.0

    // Your code...
}

void PunkOTTProcessor::processBlock (juce::AudioBuffer<float>& buffer)
{
    // Sample application
    for (int channel = 0; channel < numChannels; ++channel)
    {
        float* channelData = inputBuffer.getWritePointer(channel);
        for (int sample = 0; sample < numSamples; ++sample)
            channelData[sample] = processSample(channelData[sample]);
    }

    // Buffer application
    waveshaper.processBuffer(buffer);
}
```

## Plugins that make use of this parametric waveshaper
* Nothing yet...

