# Week 11
## Meeting Brief
We had out meeting with Gabriel to gather feedback on the PR we made for on Friday. he was overall happy with the progress we made and we were able to get some feedback on project. There was an issue with the electron app that would take up 100% of his computer resources when connecting multiple instance ( around 22 instances) which caused some delay/latency when playing the sound and a visual glitch. in addition, it caused a visual lag when loading the instances, but this error was not re- creatable. We suspect it was due to Gabriel's computer having many other applications open, so we send him a email explaining the situation and now waiting for his response.    There was also an issue with the URL parsing for the electron app where we would get and error when passing the URL of a project. This is because when pasting the URL link from the browser to the desktop app, the path might differ and prevent the page from being loaded since it cannot be found, therefor we consider using a relative path to help fix the problem. 

There was also and issue where we were getting some delay on the first playback of a score in the electron app, since each client downloads the whole score (all audio files) before starting to play. 

Other feedback he got from his student involve being able to modify the sound level per group. We also got feedback that the whole process of committing the sound and pushing the pull request is a bit confusing for student and creates a steep learning curve for them. For this issue, we are still discussing that change could be made to ease this pain point. 

For the final presentation Gabriel mentioned he will play all the pieces form a single repository which will have all his students' work. Therefor fetching file from an external repository is no longer an issue for the project. 

Gabriel also invited us to his demo, but unfortunately, I will not be able to attend due to schedule conflict with school and work. 

## Friday sprint and other
The team meet on Friday to do a work sprint. the issue solved involed: 
- Be able to save settings in the Electron app
- Optimization to fix visual lag in the Electron app (test with 22 instances minimum)
- Issue with parsing the URL in the Electron app
- Playback delay, waiting for whole score download
  
We plan also to decorate the holodeck with fabric and light projections to match the reactive UI of our project, on the 8th December. 
Eamon and Leah are planning to make their own music to have playing in the final presentation. We will be decorating the Holodesk on the 8th.
