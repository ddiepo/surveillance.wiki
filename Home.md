# High level requirements
The purpose of this project(surveillance) is to implement a system for home surveillance using network attached cameras capable of running on a low-power system.  The system will detect motion and mark video segments with motion for long term storage, storing all video for a short period of time.

# Target Platform
My specific needs is to work with up to 6 Hikvision dual-stream 4MP (2560x1440 w/ H.265) running on a rapsberry pi  3 with a USB attached hard drive for storage.  After trying out ZoneMinder, which has a reasonably nice UI and lots of capabilities, I was put off by the fact that it only stores jpg files and not the actual video stream!  That means it must process every video stream in order to be able to store anything, as such a raspberry pi 3 would never be able to keep up with 6 4MP streams.

# Dependencies
Surveillance relies on ffmpeg and [motion](https://github.com/Motion-Project/motion), in addition to what is provided in this repository.

# Putting it together
ffmpeg has the option to record video streams and break the file into pieces.  This will be used to record the main stream to the target storage partition.  At the same time, motion will run on the 2nd stream to detect movement and call out to surveillance when the motion starts and ends.  The 2nd stream is also used for live viewing (i.e. on my phone, laptop, etc.), so I picked 640x480 h.264 @ 6fps as a tradeoff for good enough for viewing and still not to hard for Motion to process.  Motion is configured to execute upon start and end of motion detection and call into surveillance so that we can mark the videos for short or long term storage.

The storage layout is expected to be something like this:
<storage base>/inProgress
<storage base>/<day>/motion/<capture with timestamps>.mp4
<storage base>/<day>/still/<capture with timestamps>.mp4

Once the <day> is too old, we'll clear everything from /still/
Once the disk usage is too high, we'll clear the oldest of /<day>/

Initially we ran into the problem where motion v3.2.12 doesn't seem to like rtsp mjpeg streams, so we were planning to work around that by having ffmpeg capture the stream and once per second write out a jpeg to the tmpfs filesystem for motion to process.  Now raspbian's repositories have motion v4.0 which is capable of capturing motion directly from the stream, so we'll be doing that instead.

# CPU Consumption
The actual capture of the high res stream is negligible CPU usage (<2%).  Running motion on 4 640x480 h.264 @ 6fps streams is consuming 60-80% of one core's CPU, where the pi v3 has 4 cores.  Ideally I'd love to be able to tell motion to only process 1 fps for detecting motion, but it doesn't appear to offer such options today.  It is assumed the process for flagging the files will have minimal overhead (since they'll just be linked, no actual data copy).

Initial trial runs with a single camera showed the entire system running at less than 10% CPU usage on a raspberry pi 3.  In this scenario the camera streams were configured at 10fps with the main stream as 2560x1440 h.265 @ 10fps and the 2nd stream as 320x240 mjpeg @ 10fps.  This was measured by running top and monitoring the 2 ffmpeg and 1 motion processes.

# Zones
The initial goal will treat each camera independently, because we'll store all of the video for a short period anyway.  Also, each stream is independently captured such that they may not line up anyway.  

The ultimate goal will be to support multiple zones and place each camera into specific separate zone.  Such that, for example, cameras A,B,C are in zone 1, and cameras D,E,F are in zone 2.  When motion is detected on any of A,B,C all captures from A,B,C are saved but D,E,F's captures are not saved.

# Camera Notes
In order to keep the full-res 2560x1440 stream at a reasonable bitrate I had to increase the camera's digital noise reduction from 50% to 75-85%, this substantially (between of 3x to 20x) reduction in the stream bitrate!
