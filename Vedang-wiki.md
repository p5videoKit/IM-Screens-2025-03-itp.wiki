Final Project: You're not allowed

https://vedanglambe.github.io/multiscreenfinal2/

This is an interactive experience where the user's own presence is both visible and invisible, based on the state of their eyes. By using eye closure as a trigger, the project explores the relationship between attention and presence — when the user is engaged (eyes closed), the artwork is visible; when they are distracted (eyes open), it fades away.

This interaction explores control, making the user reflect on their role in the experience — the screen and ghost exists only when they allow it to, through the act of closing their eyes.



How does it work?

Using a webcam feed and ml5.js's face-api for real-time face tracking, the project generates a digital "ghost" portrait made of particles that react to the presence of the viewer's face. The ghost appears only when the viewer's eyes are closed, and slowly fades away when the eyes are opened, creating an interactive, dynamic experience.

ml5.js and p5.js are used for real-time face detection and particle-based animations.

The ghost is made of particles that form a ghostly, ephemeral representation of the user’s face.

The microphone input influences the movement of the particles, adding a layer of responsiveness to sound, such as breath or ambient noise using p5.audio

The webcam resolution is dynamically scaled to improve performance and particles are generated based on pixel sampling.


Supporting piece I used as an experiment to figure out the audio input: https://editor.p5js.org/vl1201/sketches/FvXtzeU6v
