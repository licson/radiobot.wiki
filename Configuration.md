 The configuration file consists of sections, in which various parameters exists. Currently all of the parameters are required for the application to start, that may change in the future.

## Section: ports

Controls the ports used by network-facing components.

 - `http`: The port that the HTTP server listens to.
 - `helper`: The port that the TCP helper server listens to.

## Section: station

Basic radio station information that will be used by `shoutcast` and `player` component.

 - `name`: The name of the radio station.
 - `description`: Basic text introduction to the station.
 - `url`: The URL to the station's website. Can be left empty.
 - `public`: Used in the `shoutcast` component for scrapers to know the public visibility of the radio channel.

## Section: icy

Configures the Shoutcast output module.

 - `meta_int`: The interval (in bytes) to inject title messages to audio stream.

## Section: output

Controls the quality and bitrate of audio output.

 - `samplerate`: The sample rate of the output stream.
 - `channels`: The number of output channels, currently supports mono (1) or stereo (2).
 - `bitrate`: The bitrate of audio output.
 - `normalize`: Boolean flag to enable Dynamic Range Normalization. **Warning: increases streaming latency and CPU usage**

## Section: hls

Configures the HLS output module.

