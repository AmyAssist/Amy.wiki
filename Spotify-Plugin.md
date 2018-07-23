# Plugin info
This plugin provides the most important functions to use Spotify. The existing functionalities make it possible to play your own [playlists](https://github.com/AmyAssist/Amy/wiki/Spotify-Plugin#playlists), the featured [playlists](https://github.com/AmyAssist/Amy/wiki/Spotify-Plugin#playlists) and change between your [connected devices](https://github.com/AmyAssist/Amy/wiki/Spotify-Plugin#device-control).  
Of course the most important [music player features](https://github.com/AmyAssist/Amy/wiki/Spotify-Plugin#player-features) like play, pause, resume, skip, back and a volume control are also implemented.  
To [setup the connection](https://github.com/AmyAssist/Amy/wiki/Spotify-Plugin#connect-your-spotify-account) to your Spotify account you have to create the login link first.

All these features are also available in our [Web app](https://github.com/AmyAssist/Amy-Web).

## Plugin features
The following segments will explain the various features the plugin provides. The commands presented will have jsgf form as there are sometimes too many possible alternatives for one command to list them entirely. You can read all about the jsgf form we use [here](https://github.com/AmyAssist/Amy/wiki/Annotations) at the paragraph `@Grammar`.

### Connect your Spotify account
You have to connect your Spotify account once before you are able to use this feature. This works best in our [Web app](https://github.com/AmyAssist/Amy-Web). There you have to enter your ClientID and the ClientSecret to genereate your authentication link. Follow the steps to login to your account and enter the Acces Token afterwards.  

### Player features
Here are all possible speech commands listed for the Spotify music player.  
* `(music|spotify) play [music]` This command starts to play music. Spotify has to be opened on one of your devices.
* `pause the music` This command pauses the playing music.
* `resume the music ` This command resumes the paused music.
* `skip a track` This command skips your actual track and continues with the next track.
* `go back a track` This command gets you back to your previous track and plays it again.
* `set music volume (mute|max|up|down)` This command lets you control the volume of the Spotify player. This volume control influences only the Spotify player volume and works independently from your device volume.

### Playlists
Amy can play all your personal playlists and the featured playlists provided by Spotify.  
The speech command for Amy to get the featured playlists is `get featured playlists`. You will recieve a numbered list with all the featured playlistst where you can choose from with the command `play featured playlist #`.  
This works similar with your own playlists. Thee speech command for Amy to get your own playlists is `get own playlists`. You will also recieve a numbered list wih all your own playlists. To choose the desired playlist the command `play own playlist #` has to be used.  
The `#` stands both times for the number of your playlist.

### Device control
If you have multiple devices connected to your Spotify account you can switch between them. `get devices` is the command to list all your connected devices. After getting all your connected devices you can select the desired device with the command `spotify set device #`.