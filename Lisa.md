## Lisa's [class repo](https://github.com/Lisa-HuangZijin/ims-2025-Lisa);-D ##

### Week 1 ###
- created a github repo for the class
- first time to use the wiki page
  - learned some basic formatting written in Markdown

[assignment1](https://editor.p5js.org/Lisa-HuangZijin/sketches/7j5JbKo39)  
For assignment1, I mainly explore creating 3D object using p5js, and try to “render” it in a different way-this isn’t rendering in the traditional sense using p5.js. Instead, I’m using `beginShape()` and `endShape()` to draw each face of the object individually, so that each face can have a different color — because I didn’t really like the built-in p5.js render styles and colors, haha.

---

### Week 2 ###
- used p5 mirror to have a local copy of all my p5 sketches (though met the problem that it failed to download my sketch named in Chinese ;-))
- first time run terminal inside Visual studio code!

[assignment2](https://editor.p5js.org/Lisa-HuangZijin/sketches/J3SNMDiYw)  
For assignment2, I tweaked my earlier sketch based on spring force (from [**The Nature of Code**](https://wp.nyu.edu/lisa_huang/category/nature-of-code/) )to make it responsive — it now adjusts to the window size and can go fullscreen.

---

### Week 3 ###
- learned about local storage, which could be very useful for supporting lightweight collaboration features—like saving each person’s input and combining them later to create a shared experience, or creating personalized interactive experiences that remember the viewer’s actions over time.
- learned how to make change on canvas using URL

[assignment3](https://editor.p5js.org/Lisa-HuangZijin/sketches/qDR5P7AK1)  
[small documentation](https://www.notion.so/ims03-url-for-sketch-1d244b9cec2880ae8e57d594de0eebbe)  
For assignment3, I used the example code provided by the professor to let the users be able to edit the color of the butterfly using URL.

---

### Week 4 Final Proposal ###
#### Brief ####
I plan to develop a digital lifeform on a p5.js canvas. The goal is to let users interact with it using gestures, making the interaction feel more intuitive and alive.  
#### Inspiration ####
I spotted it on the first-floor Nature of Code poster — and it’s been stuck in my mind ever since.  
<div style="display: flex; gap: 10px;">
  <img src="https://github.com/Lisa-HuangZijin/ims-2025-Lisa/blob/main/photoUsed/IMG_3676.jpg" alt="digital life shown in the Nature of Code poster" width="350">
  <img src="https://github.com/Lisa-HuangZijin/ims-2025-Lisa/blob/main/photoUsed/IMG_3677.jpg" alt="another photo of digital life shown in the Nature of Code poster" width="350">
</div>  
I may develop the one myself, but follow the same visual style(the color).

---

### Week 6 ###
[final project](https://editor.p5js.org/Lisa-HuangZijin/sketches/up6-jfkME)  
In my final project I create a creature that can interact with our hands.  
I use ml5.handPose to detect the hands and keypoints the hands have.  
- If it detects a open hand, the creature will follow your hand. 
- If it detects a fist, the creature will revolve around your fist.
- If no hands detected, it will circle around the center of the screen.  

I try to define the hand gesture through two ways-one is to use code to do, one is to use teachable machine to train the model to classify my hand gestures.  
Now it can only classify the open hand and the fist. But I believe that in the future I can use code to define more gestures.  
To see the developing process and more about how I explore the hand gestures, here is the [documentation](https://www.notion.so/Final-Project-1d944b9cec2880fca4aaf67e1ef6c425)  

<div style="display: flex; gap: 10px;">
  <img src="https://github.com/Lisa-HuangZijin/ims-2025-Lisa/blob/main/photoUsed/Screenshot%202025-05-03%20at%2001.56.00.png" alt="showing me show open hand to let the creature follow" width="350">
  <img src="https://github.com/Lisa-HuangZijin/ims-2025-Lisa/blob/main/photoUsed/Screenshot%202025-05-03%20at%2001.56.12.png" alt="me showing a fist" width="350">
</div>  
<div style="display: flex; gap: 10px;">
  <img src="https://github.com/Lisa-HuangZijin/ims-2025-Lisa/blob/main/photoUsed/Screenshot%202025-05-02%20at%2009.37.59.png" alt="a screenshot" width="350">
  <img src="https://github.com/Lisa-HuangZijin/ims-2025-Lisa/blob/main/photoUsed/Screenshot%202025-05-03%20at%2001.56.54.png" alt="another screenshot showing the creature's side view" width="350">
</div>  
  


