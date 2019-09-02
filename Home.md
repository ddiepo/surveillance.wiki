# High level requirements
The purpose of this project(surveillance) is to implement a system for home surveillance using network attached cameras capable of running on a low-power system.  The system will detect motion and mark video segments with motion for long term storage, storing all video for a short period of time.

# Target Platform
My specific needs is to work with up to 6 Hikvision dual-stream 4MP (2560x1440 w/ H.265) running on a rapsberry pi 3 with a USB attached hard drive for storage.  After trying out ZoneMinder, which has a reasonably nice UI and lots of capabilities, I was put off by the fact that it only stores jpg files and not the actual video stream!  That means it must process every video stream in order to be able to store anything, as such a raspberry pi 3 would never be able to keep up with 6 4MP streams.

# Dependencies
Surveillance relies on ffmpeg and [motion](https://github.com/Motion-Project/motion), in addition to what is provided in this repository.  (apt install motion ffmpeg)

# Putting it together
ffmpeg has the option to record video streams and break the file into segments.  This will be used to record the main stream to the target storage partition.  At the same time, motion will run on the 2nd stream to detect movement and call out to surveillance when the motion starts and ends.  The 2nd stream is also used for live viewing (i.e. on my phone, laptop, etc.), so I picked 640x480 h.264 @ 6fps as a tradeoff for good enough for viewing and still not to hard for Motion to process.  Motion is configured to notify surveillance upon start and end of motion detection so that we can mark the video segments for short or long term storage.

The storage layout is expected to be something like this:

&nbsp;&nbsp;<storage base>/inProgress<br />
&nbsp;&nbsp;<storage base>/\<day\>/motion/\<capture with timestamps\>.mp4<br />
&nbsp;&nbsp;<storage base>/\<day\>/all/\<capture with timestamps\>.mp4 

Once the \<day\> is too old, we'll clear everything from /all/ to remove the segments that did not have motion.
Once the disk usage is too high, we'll clear the oldest of /\<day\>/

Initially we ran into the problem where motion v3.2.12 didn't operate correctly with our camera's rtsp streams, so we were planning to work around that by having ffmpeg capture the stream and once per second write out a jpeg to the tmpfs filesystem for motion to process.  Now raspbian's repositories have motion v4.0 which is capable of capturing motion directly from the stream, so we're using that capability.

# CPU Consumption
The actual capture of the high res stream is negligible CPU usage (\<2%).  Running motion on 4 640x480 h.264 @ 6fps streams is consuming 60-80% of one core's CPU, where the pi v3 has 4 cores (i.e. ~20% of the total CPU available).  Sadly motion does not offer the ability to reduce the frequency at which it processes frames for motion detection.  The surveillance process itself is expected to have negligible overhead given its task is only for creating hard links and deletes.

# Zones
The initial implementation will treat each camera independently, because we'll store all of the video for a short period anyway.  Also, each stream is independently captured such that the segments may not line up anyway.  It does not seem that grouping cameras into zones would add any value at this point.

# Camera Notes
In order to keep the full-res 2560x1440 stream at a reasonable bitrate I had to increase the camera's digital noise reduction from 50% to 85%, this substantially (~20x) reduced the stream's bitrate, allowing enough network capacity for all the streams through a 100mbps poe switch.  Without the camera defaults these full-res streams from 4 cameras added to over 100mbps at times which resulted in significant problems (ffmpeg would just hang, motion would stop working, etc.)

# Linux Notes:
Reference this page, if run as a normal user on a system you may need to adjust it to avoid systemd wiping out files(pipes) used to communicate between motion and surveillance.
https://superuser.com/questions/1117764/why-are-the-contents-of-dev-shm-is-being-removed-automatically