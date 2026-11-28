# Week 11
## Meeting Brief
We had out meeting with Gabriel to gather feedback on the PR we made for this on Friday. There was an issue with the electron app that would take up 100% of his GPU when connecting multiple instance ( around 22 instances) which caused some delay/latency when playing the sound and a visual glitch. There was also an issue with the URL parsing for the electron app where we would get and error when passing the URL of a project. This is because when pasting the URL link from the browser to the desktop app, the path might differ and prevent the page from being loaded since it cannot be found, therefor we consider using a relative path to help fix the problem. 

There was also and issue where we were getting some delay on the first playback of a score in the electron app, since each client downloads the whole score (all audio files) before starting to play. To fix this we changed the order of download so that we can have more rapid playback

Other feedback he got from his student involve being able to modify the sound level per group. We also got feedback that the whole process of committing the sound and pushing the pull request is a bit confusing for student and creates a steep learning curve for them. For this issue, we are still discussing that change could be made to ease this pain point. 

## Friday sprint and other
The team meet on Friday to do a work sprint. the issue solved involed: 
- Be able to save settings in the Electron app
- Optimization to fix visual lag in the Electron app (test with 22 instances minimum)
- Issue with parsing the URL in the Electron app
- Playback delay, waiting for whole score download
We plan also to decorate the holodeck with fabric and light projections to match the reactive UI of our project, on the 8th December. 

