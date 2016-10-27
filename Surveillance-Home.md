Welcome to the surveillance wiki!

# High level requirements
The purpose of this project(surveillance) is to implement a system for home surveillance using network attached cameras capable of running on a low-power system.  The system will detect motion and save only those video files (and the files immediately preceding).

# Target Platform
My specific needs is to work with up to 6 Hikvision dual-stream 4MP (2560x1440 w/ H.265) running on a rapsberry pi  3 with a USB attached hard drive for storage.  After trying out ZoneMinder, which has a reasonably nice UI and lots of capabilities, I was put off by the fact that it only stores jpg files and not the actual video stream!  That means it must process every video stream in order to be able to store anything, as such a raspberry pi 3 would never be able to keep up with 6 4MP streams.

# Dependencies
Surveillance relies on ffmpeg and [motion](https://github.com/Motion-Project/motion), in addition to what is provided in this repository.  

# Putting it together
ffmpeg has the option to record video streams and break the file into pieces.  This will be used to record the main stream to a tmpfs (in memory) partition.  At the same time, motion will run on the 2nd stream (I'm using the lowest resolution 320x240 mjpeg stream to keep cpu down) to detect movement and call out to surveillance when the motion starts and ends.  Motion is configured to execute upon start and end of motion detection.  It will call into surveillance which will identify the proper segments of the main stream to store.

One problem we ran into is that motion doesn't seem to like rtsp mjpeg streams, so we will work around that by having ffmpeg capture the mjpeg stream and once per second write out a jpeg to the tmpfs filesystem.  Motion will be configured to read this jpeg as its source.

# CPU Consumption
Trial runs with a single camera showed the entire system running at less than 10% CPU usage on a raspberry pi 3.  In this scenario the camera streams were configured at 10fps with the main stream as 2560x1440 h.265 @ 10fps and the 2nd stream as 320x240 mjpeg @ 10fps.  This was measured by running top and monitoring the 2 ffmpeg and 1 motion processes.  It is assumed the process for flagging the file and moving from tmpfs to persistent storage will have minimal overhead.

# Limitations
The initial goal will treat all cameras as the same zone, such that motion on any will trigger the saving of all.  

# Future
The eventual goal will be to support multiple zones and place each camera into specific separate zone.  Such that, for example, cameras A,B,C are in zone 1, and cameras D,E,F are in zone 2.  When motion is detected on any of A,B,C all captures from A,B,C are saved but D,E,F's captures are not saved.

# Camera Notes
In order to keep the full-res 2560x1440 stream at a reasonable bitrate I had to increase the digital noise reduction from 50% to 75%, this substantially (between of 3x to 20x) reduction in the stream bitrate.
