

to stream:
this command WORKS :D

`$ cvlc v4l:///dev/video0 --sout '#transcode{vcodec=mp4v,vb=2500,acodec=mpga,ab=128}:standard{access=http,mux=ts,dst=:8080}' `



to receive:
`$ vlc http://192.168.1.201:8080`



*check that the webcam is video0 with:

`$ls /dev/video*`
