

to stream:
this command WORKS :D

`$ cvlc v4l:///dev/video0 --sout '#transcode{vcodec=WMV2,vb=1500}:standard{access=http,mux=ts,dst=:8080}'`

Ignore the wall of errors, it's fine.



to receive:
`$ vlc http://192.168.1.201:8080`



*make sure you have the right ip and video source
