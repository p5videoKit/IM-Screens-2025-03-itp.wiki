05/02 
[Panopticon](https://paul.tube/-ims-2025-paul/imsFinalProject/)

This is a project about surveillance. 

The camera identifies faces and immediately zooms in on them. After a few seconds, it snaps a screenshot of the face and stores it. It's meant to look like a security camera, to catch people off guard and amplify the fact that they're being watched.

I used ChatGPT for some bug fixing (particularly with facemesh. I had a couple of hiccups with it.

-----
[paul's repo](https://github.com/paul-hanna/-ims-2025-paul)

4/25 Update

I tried playing around with the face tracking part of ML5.js. Not super successful this week, so all I currently have is this video filter. Kind of eerie right now. Going to keep working on the tracking bit as it's the most important. Wondering if I should keep trying to track face or maybe just do figures/people in general.

Question: anyone with a good tracking suggestion?






------
project description

panopticon, kinda

I want to create a surveillance camera that detects faces and slowly starts to zoom in on them. I want it to be able to detect multiple faces.

Plan:

* Use ml5.js or other tracking library to get face tracking
* Figure out how to get digital video manipulation so we "zoom" in on subjects (face mesh?)
* Create an interface that briefly snaps surveillance style photos/shows multiple faces at once so it isn't just used by one person
* Create interface so that someone can log in, can control the camera. Move it, choose subjects to focus on. See a quick database of snapshots?

Ideas:

Potentially add parameters for entire subject/face focus. Add parameters for potential filters/shaders?

Would like to add audio manipulation (though uncertain how viable). Microphone far away from screen, audio output from screen.

