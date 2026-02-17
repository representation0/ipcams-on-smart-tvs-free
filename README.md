# Free-ish IPcam Viewing on Roku/Smart TV

Write up and example configs of how I got my camera streams to display on Rokus/Roku TVs. There might be a better way to do this, but I haven't found one. This should work on any smart tv with Plex/Jellyfin apps. Some smart tvs might have a good IP camera app making this uneccesary. Free-ish because the Plex part of this writeup might include things that are behind plexpass, but you can just use Jellyfin. I'm assuming if you've gotten to the point of reading this that I don't need to explain how to spin up servers/the basics of homelabbing. I have an uneccesarily complex homelab but most of this can be done entirely on one machine. 

**BIG CAVEAT** If you are already using Plex or Jellyfin, this could expose your streams to others you've shared your server with depending on your settings. Be smart about it. I setup a completely new/different Jellyfin server just for my cameras. 

In all of the examples I've removed usernames/passwords and replaced them with `<username>` and `<password>`, sub your values where those exist. Obviously my IPs will be different so you'll have to sub the ips for your cameras/servers in the configs.

## Camera setup

For this to work, you have to have cameras that make their streams available via RTSP/RTMP or some other non-proprietary streaming protocol. I don't know the unique setup for every IP camera, but I can provide the steps for Reolink cameras. I am using Reolink cameras because they have been a good combination of quality, price, and configurability for me. You may need to figure out how to enable streams/what the URLs for those streams are on your specific camera make/model.

1. Connect the camera to your network
2. Open up the Reolink app and click your camera

    ![](screenshots/reolink_app.jpg)

3. Go to advanced network settings

    ![](screenshots/reolink_app_network.jpg)

4. In Server Settings, enable RTSP and/or RTMP
    
    Which one you turn on depends on whether you're using Jellyfin or Plex. As I state later in this guide, my Plex instance didn't seem to want to play the RTMP

    ![](screenshots/reolink_app_server_settings.jpg)

## The m3u File

This method relies on using an m3u playlist file to create live TV channels in Jellyfin/Plex. I've included the file in [example-configs](example-configs/ipcams.m3u). 

Your file will likely have the same type of stream in it for each camera. I am using [Frigate](https://github.com/blakeblackshear/frigate), which uses [go2rtc](https://github.com/AlexxIT/go2rtc) on the back end, for my camera recording, so I added examples of both direct stream protocols and examples of streams from go2rtc. If you are using Frigate you will have to have the 1984 port defined in your docker config/open on your hosts firewall. Plex does not seem to like the RTSP streams, so if you're going to use Plex, I would use RTMP/HLS. If your cameras do not have RTMP/HLS available and you don't already use Frigate, you can spin up go2rtc on its own and have it ingest the streams then restream them in HLS. 

- The Front Porch camera is an example of the RTMP stream directly from a Reolink camera. 

- The streams with 1984/api in them are go2rtc's restreams in HLS. 

- The back porch stream is an example of an RTSP stream direct from a camera. 

- The last stream is a live stream of manatees that I crated via ffmpeg and go2rtc in order to show a stream playing in Plex/Jellyfin and not have a screenshot of my security cameras, which show the outside of my house, floating around the internet.  

```
#EXTM3U
#EXTINF:-1 group_id="1" group-title="ipcams",Front Porch
https://10.69.187.69/flv?port=1935&app=bcs&stream=channel0_main.bcs&user=<username>&password=<password>
#EXTINF:-1 group_id="1" group-title="ipcams",Garage Outside
http://10.69.0.42:1984/api/stream.m3u8?src=garage_outside
#EXTINF:-1 group_id="1" group-title="ipcams",Garage Side
http://10.69.0.42:1984/api/stream.m3u8?src=garage_side
#EXTINF:-1 group_id="1" group-title="ipcams",Garage Inside
http://10.69.0.42:1984/api/stream.m3u8?src=garage_inside
#EXTINF:-1 group_id="1" group-title="ipcams",Doorbell
http://10.69.0.42:1984/api/stream.m3u8?src=doorbell
#EXTINF:-1 group_id="1" group-title="ipcams",Back Porch
rtsp://<username>:<password>@10.69.187.169:554/Preview_01_main
#EXTINF:-1 group-title="ipcams",Manatees
http://10.69.0.42:1984/api/stream.m3u8?src=manatees
```

## Adding Cameras to Jellyfin

I'm not going to cover setting up Jellyfin. They have docs for that [here](https://jellyfin.org/docs/general/installation/). 

I did include a very crude quick docker-compose in the [example-configs/jellyfin](example-configs/jellyfin/docker-compose.yml). You probably shouldn't run Jellyfin as root, for testing I didn't go through setting up a different user account and setting a UID/GID Jellyfin to run as, but you should. You'll need to add config and cache dirs in the same directory as the docker-compose file for them to pass through to the container. 

Once you have a Jellyfin server set up:

1. Upload your m3u file somewhere that Jellyfin can see it

    I put mine in the config folder that is passed through to the docker container.

2. Connect to your Jellyfin server

3. Open the menu in the top left

    ![](screenshots/jellyfin_home.png)

4. In the main menu got to the dashboard

    ![](screenshots/jellyfin_main_menu.png)

5. Go to the live tv section

    ![](screenshots/jellyfin_admin_menu.png)

6. Click "Add Tuner Device"

    ![](screenshots/jellyfin_live_tv.png)

7. Select "M3U Tuner"

    ![](screenshots/jellyfin_m3u_tuner.png)

8. Select your M3U file

    ![](screenshots/jellyfin_select_file.png)

Once you have done all of this, the channels will show up under your live TV channels in your home screen. 

![](screenshots/jellyfin_channels.png)

You can then add them to favorites as well so they're easy to get to

![](screenshots/jellyfin_favorites.png)

The streams might take a second to buffer but they'll play on any device that has the Jellyfin app now.

![](screenshots/jellyfin_playing_stream.png)

## Doing this in Plex

**Another Caveat** Doing this in Plex is slightly more involved because it doesn't let you import the m3u directly. Plex also has a lot more weird quirks than it should for software that many people pay for.

As with Jellyfin, I'm not going to cover setting up Plex. They have documentation [here](https://support.plex.tv/articles/200264746-quick-start-step-by-step-guides/). 

Since Plex cannot ingest the m3u file directly, we have to use another piece of software called [Dispatcharr](https://github.com/Dispatcharr/Dispatcharr) to emulate an HDhomerun so that Plex will pull the channels/streams from that server. This can run on the same machine as your plex server. I have added a docker-compose example in [example-configs](example-configs/disptacharr/docker-compose.yml). In the config I am using the default 9191 port, but in the screenshots you will see 9192, because I'm running multiple instances of Dispatcharr on the same machine for testing. 

### Dispatcharr setup

Once you have Dispatcharr setup, log into your Dispatcharr server:

1. Go to the settings menu and go to stream settings. Set the user agent to VLC and the default streaming profile to proxy

    ![](screenshots/dispatch_stream_settings.png)

2. Go to the M3U and EPG Manager menu, click the add M3U button in the top right

    ![](screenshots/dispatch_m3u.png)

3. In the menu that comes up, add a name like ipcams, change the account type to Standard, click the box under Upload Files to upload your m3u, and click save

    ![](screenshots/dispatch_add_m3u_menu.png)

4. The channels will not be added automatically, the status will go Pending and you will have to re-open the menu with the edit button, then click groups at the bottom right

    ![](screenshots/dispatch_m3u_pending.png)

5. The group that was set in your m3u file with the field group-title will be greyed out, you will have to click it to enable it and it will go green, then click save and refresh

    ![](screenshots/disptach_select_group.png)

6. The streams will show up under the streams side of the channels menu. You will have to select them and then hit create channels

    ![](screenshots/dispatch_create_channels.png)

7. Under the create channels menu I'm using start from custom number to set the channel numbers as they will show up in Plex. You don't have to do this if you don't have any other streams going into Plex.

    ![](screenshots/dispatch_create_channels_menu.png)

8. Once you create the channels, they will show up in the channels side of the channels page. Your HDHR address and EPG address will be accessable from here. These will be used in the setup inside of Plex

    ![](screenshots/dispatch_hdhr.png)

    ![](screenshots/dispatch_epg.png)

### Plex Setup

Log into your Plex server

1. Go to the settings menu by clicking the wrench icon in the top right. The bottom of the menu on the left includes the Live TV and DVR settings

    ![](screenshots/plex_manage_menu.png)

2. Click on the Set Up Plex Tuner button. If your Dispatcharr server isn't automatically found, you can grab the link from the previous steps on the Dispatcharr server under the HDHR button on the channels page and click the link in the tuner setup that says you can enter the address manually. 

    ![](screenshots/plex_tuner_setup.png)

3. Do not add your postal code. Click the link that says "Have an XMLTV guide" below the postal code input and it will give you a menu to enter your EPG url from Dispatcharr. Add your EPG url in the XMLTV Guide input and hit continue 

    ![](screenshots/plex_epg.png)

4. The channels will show up with EPG matches already setup. Click continue again

    ![](screenshots/plex_tuner_channel_match.png)

5. You dvr setup will show up like this now

    ![](screenshots/plex_dvr_final.png)

6. The channels will now show up in your plex library under Live TV and you will be able to play the videos on devices that have the Plex app includig your TV

    ![](screenshots/plex_channels.png)

    ![](screenshots/plex_playing_stream.png)