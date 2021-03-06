# Are you a white label IPTV/CCTV solution?
* Yes
![IPTV Workflow](https://github.com/fastogt/fastocloud_admin/blob/master/docs/images/iptv_workflow.png)

# Panel:
## What types of the stream can I create in the panel?
1) Proxy/Origin url
2) Relay/Restream url (Need media part)
3) Encode/Transcode url (Need media part)
4) Catchup, timeshift, PPV event and other (Need media part)
![Stream types](https://github.com/fastogt/fastocloud_admin/blob/master/docs/images/panel/streams_types.png)

## Relay/Encode not in playing state how can I debug it?
1. Check your input in VLC
2. Check your input via `wget` on server
3. Read logs, press edit and find log file
4. Change parsers
5. Try to relay audio/video part
6. Try to disable audio/video part

## How many streams I can relay/transcode?
* it all depends on your hardware (Realy take about 0,5-1% CPU as result 100-200 relays per server)

## Do you support GPU transcoding?
* Yes, Nvidia and Intel MFX and any other if you find gstreamer plugin for GPU

## How to relay/encode youtube links?
* In input should be checked SteamLink checkbox

## Can be youtube links as VODs?
* Yes

## How can I sync panel and media part?
* Connect, activate according `license_gen` output.
![Activate panel](https://github.com/fastogt/fastocloud_admin/blob/master/docs/images/panel/activate_media_part_in_panel.png)

## My channels without EPG how to fix?
* You need to update EPG id for your channel.
![EPG ID](https://github.com/fastogt/fastocloud_admin/blob/master/docs/images/panel/epgid.png)

## How to add subscribers?
* Press subscriber button
![Add subsriber](https://github.com/fastogt/fastocloud_admin/blob/master/docs/images/panel/add_subscriber.png)

## Where i can find logo/epg for channels?
* Press meta streams/vods button on [FastoCloud website](https://fastoclod.com)
![Add subsriber](https://github.com/fastogt/fastocloud_admin/blob/master/docs/images/panel/meta.png)

## What streams ready for production?
* Stream quality should be more than 80%, also check how many restarts have a stream.
![Stream quality](https://github.com/fastogt/fastocloud_admin/blob/master/docs/images/panel/streams_quality.png)

## How to start ./server.py in background?
* `pm2 start server.py --interpreter python3 --interpreter-args -u`

## How to autostart ./server.py after machine restarts?
* `pm2 startup`

# Subscribers website:
## What is it Device?
* Device it is a unique entry on subscribers side which equal 1 connection,

## How can I create a device?
* Devices menu item
![Create device](https://github.com/fastogt/fastocloud_admin/blob/master/docs/images/subscriber/create_device.png)

## What players platforms do you support?
* Android/IOS/MacOS/Windows/Linux/FreeBSD/RPI and other
![Supported platfroms](https://github.com/fastogt/fastocloud_admin/blob/master/docs/images/subscriber/downloads.png)

## Can I use other players?
* Yes, every device has a playlist button to download m3u file, this file have unique device-specific links (1 connection), these links you can play in VLC.

## Profile page, client information?
* On the profile page subscribers can see information about the account.
![Profile page](https://github.com/fastogt/fastocloud_admin/blob/master/docs/images/subscriber/fastotv_profile.png)

## How to select streams?
* Streams menu item
![Select streams](https://github.com/fastogt/fastocloud_admin/blob/master/docs/images/subscriber/select_streams.png)

## How to select VODs?
* VODs menu item
![Select vods](https://github.com/fastogt/fastocloud_admin/blob/master/docs/images/subscriber/select_vods.png)

## How to select catchups?
* Catchup menu item
![Select catchups](https://github.com/fastogt/fastocloud_admin/blob/master/docs/images/subscriber/select_catchups.png)

# Players:
## My stream not playing in FastoTV players, what I should do?
* Check sources via VLC
* Change network from 3G to WIFI or vice versa
* iPhone/iPad can play only hls streams
* Your server should have both IP interfaces IPV6 and IPV4

## Firestick green video?
* This happens because you have a low-quality stream, change the size to HD or find other more good quality sources.
![FireStick Green Image](https://github.com/fastogt/fastocloud_admin/blob/master/docs/images/player/firestick_issue.jpg)

## Do you have API?
* Yes [python](https://github.com/fastogt/pyfastocloud) [go](https://github.com/fastogt/gofastocloud)

# Other:
## Why you better than XtreamUI (Xtream Codes)?
1. We have own media part based on GStreamer.
2. GPU transcoding streams
2. CCTV Integration with ML modules
3. AD Insertion into the stream
4. Free EPG
5. Lazy Catchups on server-side, same catchups shared between users, available in all platforms
6. Own players, send message to the subscriber in realtime
7. Technical and hardware support, help for publishing apps to App Store, Play Store, sign apps (White label), server hardware consultation
8. Marketing promotion
9. Payment methods customization can be any payment merchant(Stripe, PayPal, Bitcoins)
10. DRM integration
11. Timeshifts, logo/effects in the stream, Pay Per View events, youtube/twitch links in-app
12. Support team
- Sure, we have disadvantages.



# Help how-to videos:
## Do you have videos about how to use the solution?
- [Yes](https://www.youtube.com/c/FastoGTTeam/videos)