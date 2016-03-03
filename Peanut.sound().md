**REQUIRES HTML**

Establish, manage, and play sound files.

Format: 
``` javascript
var Music = new Peanut.sound("PATH", VOLUME, LOOP)
```
```PATH``` is the actual file and where its coming from...
say I'm loading a music file that's stored in the local folder "Music" then my path would be ``` "Music/sound.mp3" ```

```VOLUME``` is the the level of sound it will play from 0-100...

```LOOP``` is set to either ```true``` or ```false```, if ```LOOP``` is set to true then the audio will continue to play and vice versa...

Example Usage:
```javascript
var BackgroundM = new Peanut.sound("Music/background.mp3", 100, true)
```

Next you have functions that the sound can perform like
```javascript
BackgroundM.play()
```
It will play the audio file, at the selected volume, and will loop if ```LOOP``` is set to true.

```javascript
BackgroundM.stop()
```
It will stop the audio file, but can be started again.

```javascript
BackgroundM.init(volume, loop)
```
Re-define the arguments (VOLUME AND LOOP) previously defined in ```new Sound( VOLUME, LOOP )```

```javascript
BackgroundM.remove()
```
Contrary to ```.stop()```, ```.remove()``` will not allow the audio file to played again.

Example usage:
```javascript
Band = new Peanut.sound("music/bandsounds.mp3", 100, false);
Band.play()
```