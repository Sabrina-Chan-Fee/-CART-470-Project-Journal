# Week 10
## Meetign Brief
For last week's meeting, Gabriel showed up in person. We discussed about what are the next task we should do. We had a few request to add to his repo, which involves the following: 
- Create an Electron-Based Testing Environment for Multiple Instances
  - This was the highest priority for the team, since Gabriel explained that form a usability stand point, it was frustrating for the users to have to open multiple tab and click the start buttton.  
- Score preview - zoom in/out
- Add spacebar shortcut to play/stop
- Fetch/download audio files from central repository ( which we already have in our version)
- Score preview - Live editing

We also discuss about what reactive UI we want to do for our version of the project. We landed on  Leah's idea of colorful circle appearing when the phones are playing sound.
<img width="1288" height="786" alt="image" src="https://github.com/user-attachments/assets/4ea55cf8-d54a-4554-8db4-c4f7c9fc06df" />

We decided to create issue on GitHub and meet up on Friday to work on these issue. We were able to complete the issues on Electron-based testing environment, zoom in and out of the score preview, the space bar short cut and the reactive UI.

## Visual.js
We implemented the reactive UI for the phones, using p5 library. 
We used Tone.js which allows us to get the audio volume (using tone.meter), the final audio output from the phones (.getDestination()) and the decibel value(.getValue()). the get Value method allows you to get the decibel value by returning a negative number for quiet audio and a number closer to 0 for louder audio. 
```
const meter = new Tone.Meter({ smoothing: 0.85 });
Tone.getDestination().connect(meter);
```
<img width="20%" alt="image" src="https://github.com/user-attachments/assets/41e27f3f-3bc4-4cdb-be22-01db7b4eaa39" />
<img width="20%" alt="image" src="https://github.com/user-attachments/assets/ff74f696-7bcf-4767-9d1e-9d0637f67e61" />


For volume above -50 db, the script will use p5 to create circle with random, position, color value, size and direction/movement. by using the getValue method we use it to increase the circle size parallel to the volume.  

We use alpha value to change transparency and have the circle fade away gradually when the audio stops.

## Wakelock.js

The goals of this script is to use the screen wake lock API to tell the browser on the phone to keep the screen open while the user is currently using the page. So when a user clicks starts, the script will ask the the phone to keep the screen on and once the player quits or changes tab, the wake lock script ends. 
```
//asks for permission to stop the phone screen from automatically turning off.
lock = await navigator.wakeLock.request('screen');
```


