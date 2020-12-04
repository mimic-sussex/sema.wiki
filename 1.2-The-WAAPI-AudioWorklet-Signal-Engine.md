Sema's [signal engine](https://github.com/mimic-sussex/sema/blob/master/client/audioEngine/audioEngine.js) is a core module responsible for everything audio-related, including control, rendering and playback.

The signal engine implements the singleton pattern for modularisation and it is therefore self-contained. It communicates externally through the [publish-subscribe messaging system](https://github.com/mimic-sussex/sema/wiki/011-The-Publish%E2%80%93Subscribe-messaging-system) (check an example of how messaging is implemented for the signal engine) and an extensible message protocol.   

This module builds a simple WAAPI graph with a [Web Audio API AudioWorklet](https://developer.mozilla.org/en-US/docs/Web/API/AudioWorklet) node for high performance, a destination node for sound playback, and on-request analyser nodes for visualisation. It also sets I/O channels and media streams that will be processed in the audio thread.  

![signal engine](https://github.com/mimic-sussex/sema/blob/master/docs/img/audio-engine.png)

Sema's signal engine implements the AudioWorklet pattern where the AudioWorkletNode loads a custom AudioWorklet processor, the [maxi-processor.js](https://github.com/mimic-sussex/sema/blob/master/client/audioEngine/maxi-processor.js). The former runs on the main Javascript thread, and the later runs on a high-priority audio-dedicated thread, the *AudioWorkletProcessor* (AWP) scope. These two components communicate through an asynchronous messaging system which we use to: 
* inject DSP code to dynamically evaluate on the AWP scope
* inject audio samples that are load asynchronously in the main thread
* receive signals to use in machine learning processes 
* receive signals for real-time visualization in a dedicated dashboard widget       

Another component to consider in the audio engine 