[Shane's Class Repo](https://xueyu333.github.io/ims-2025-shane/)

## Concept: Time-lapse Group Photo Collage / Stacking People Over Time

——A time-lapse group photo created by layering body snapshots of passersby over time.

It's like a big group photo that slowly builds up over time. Using body segmentation, it captures people as they pass by, and each person's snapshot gets added to the screen. The photos start piling up—one by one—until it looks like a crowd. 

People who pass by later can see who was there before and can also join in, becoming part of this “group photo.”


## Interaction Flow：

- When a person is detected, start capturing an image every 3 seconds (using body segmentation).
    
    
- Drop snapshots from the top of the canvas, each accompanied by a line of text that disappears after 5 seconds. The image continues to fall until it lands on the ground.
   
- Use the index finger to disturb the positions of the images. Pinching with the thumb and index finger to grab an image and throw it upward. If the image hits the top edge of the canvas, it will be removed, helping to prevent memory overload by removing excess photos.
    
- If the canvas has accumulated 95% of its image capacity, the oldest images will automatically be removed in the order they were created—removing half of the total number of images. (To prevent lag caused by excessive memory usage.)

（Update(05/02): I found some issues in my code, but they’ve been fixed. The updated parts include: for example, the timer now resets every time a person is detected, and the countdown has been extended to 5 seconds. Also, previously I placed the removeHalfImages code in the wrong location, which caused images to keep piling up without being removed—even when they reached the set percentage of the canvas.)