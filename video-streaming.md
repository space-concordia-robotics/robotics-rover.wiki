
to stream:
concatenate these string and run in terminal:

cvlc v4l2:///dev/video0 or cvlc v4l2:///dev/video1

:v4l2-standard=:live-caching=300:sout=#transcode{vcodec=WMV2,vb=800,acodec=wma2,ab=128,channels=2,samplerate=44100}:http{dst=:8080/stream.wmv} :sout-keep***

to receive:
$ vlc http://192.168.1.201:8080/stream.wmv



*check that the webcam is video0 with:
ls /dev/video*
