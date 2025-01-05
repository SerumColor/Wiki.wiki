![image](https://github.com/user-attachments/assets/fb991648-eee8-4a1d-bbc4-07abb8389fe7)

_Alright, for the sprites... the first thing you should do is create frames that contain the sprites. The button you'll use to create a frame is "To Source Frame." The goal is to bundle your sprites in a single or a few frames, making everything easier to manage. The "To Source Frame" button will allow you to create an original frame, which you'll make with the original amber colors._

_As an example, I'll show you how to create sprites for numbers. This method isn't the only way to create your sprite frames; it's the method I use, and it works well._

Navigate to the Main editor -> Colorization mode
>![image](https://github.com/user-attachments/assets/780f6add-25ea-4234-832c-6ec73bb542f4)

_The first thing you need to do is_ completely color a frame in amber/dark orange_
>![image](https://github.com/user-attachments/assets/316b70a9-ec61-49e7-bfbf-9e46f01e7fb2)

_A quick note: for the `To Source Frame` button to work and be able to create a frame, the frame you’ve created must only contain the original amber colors. These could be the **first 16 colors when doing a newer Stern** or **4 colors for many older games**. In my case, my ROM is 4-color, so I can only use the first 4 colors._

>![image](https://github.com/user-attachments/assets/b5a374a5-a09a-4ce8-98a8-d366e6a51f88)

_Now, on your frame, you need to `CTRL+C & CTRL+V` the thing that you would like to turn into a sprite. In my case that will be number 0-9._

>![image](https://github.com/user-attachments/assets/564cd6b6-077d-4904-9254-eea632020ee5)

_You’ll notice that around all the letters and numbers, there’s always a black border, so it’s important to include this black border in your sprites._

>![image](https://github.com/user-attachments/assets/a37233bd-f167-4a57-83bf-92ddfeb4ad2f)

_The easiest way to add the black border is to select all your numbers using the magic wand tool by holding `CTRL+ALT` and clicking on one of the numbers with the left mouse button. **This will select all pixels that share the same RGB value as the original pixel you clicked on.**_

>![image](https://github.com/user-attachments/assets/74fe56fb-fb46-4945-8e32-5f28ecfda0fb)

_Once your numbers are flashing because they are selected, you can easily add the black border by selecting the black color first, and then adding shading to the top, bottom, left, and right. This follows a great shading technique used by every advanced Serum user._

>![image](https://github.com/user-attachments/assets/808359da-5a2f-4252-8224-f08e3b583364)

_Now, you’re ready to create a "source/original" frame, but there is plenty of space on this frame that you can use for other sprites, such as words. You can copy the word "BONUS" and paste it onto this frame, as well as other words as long as there is space._

_Once again, it’s important that what you copy/paste here is not colored; it must absolutely use the original amber/orange colors. Why? The software compares the original amber color values with the PinMAME rom frames. If you do not follow the basic amber palette the sprite will not be detected!_

_Once your frame is full and the black borders are present, you can click the "To Source Frame" button._

**Now click on the `To Source Frame` button**

_This should add a completely new frame at the end of your project. You can now color the numbers and words on this new frame. The frame you used to create this original frame can now be returned to its original state by using the square tool and **drawing a rectangle over the entire frame while holding the `SHIFT` key.**_

_Sprites can also be images. Here’s an example of how I organize my sprites:_

>![image](https://github.com/user-attachments/assets/a8b841a3-e172-4d34-a939-8bcb0a97c0ff)

_I add random elements to ensure that this frame is completely unique and that my comparison masks won't mistakenly identify it. Here is this uncolored frame:_

>![image](https://github.com/user-attachments/assets/9cecc591-bb94-49d0-bed3-0e69f310fb15)

_Now that it's colored, you need to (in my case) create a sprite for each number (words can be a single sprite instead of each letter separately). To do this, you must select the entire number, including the black border._

>![image](https://github.com/user-attachments/assets/b7945a84-eb90-4a55-b4fb-9ef3be531603)

_Once selected, press `CTRL+C` to copy it. Then, go to the sprite window, enter a name for your sprite, and click the `+` button._

>![image](https://github.com/user-attachments/assets/3711fe7d-1d95-4901-8309-07dfda78f0f0)

_Then, press `CTRL+V` to paste what you just copied._

>![image](https://github.com/user-attachments/assets/3c841aff-6933-4d8a-9b66-ea5fa256a627)

_So, repeat this process for all the numbers and words that can appear in front of your logos. A sprite can also contain multiple words, like:_

>![image](https://github.com/user-attachments/assets/49520876-9180-492d-9f13-2e3a3f29a77e)

_Next, define the detection zones on each sprite by drawing a box on a region of the sprite that will uniquely identify that specific sprite.  You are looking for a series of pixels that will only exist in that sprite and nowhere else, otherwise your sprite may appear when/where you don't expect it. Drawing the detection zone is done by holding `Right click + drag`_

>![image](https://github.com/user-attachments/assets/55b43766-bfa8-4a48-847b-3e48237368ee)

_You can define up to four detection zones per sprite.  This is useful for sprites that fly across the screen and part of the sprite is off screen, so you could have a detection zone on the left edge of the sprite for when it first appears on the right side of the screen, and a second detection zone on the right edge of the sprite for when it has partially scrolled off the left side of the screen.  You use the drop-box here to define the four detection zones._

>![image](https://github.com/user-attachments/assets/3d0a4691-3adf-45be-94a4-1e76326693e4)

_Only one detection zone is sufficient for sprites that are always visible, but multiple is useful when you can have multiple layers of sprites, so one sprite can partially hide the second sprite._

_Finally, click the button below to add the currently selected sprite to a single frame or multiple selected frames. If multiple frames are selected, the sprite will be applied to all of them._

>![image](https://github.com/user-attachments/assets/34784618-2827-4f6c-b7e6-d01ef5d94bda)

Keep in mind that each frame can hold a maximum of 32 sprites. While it's rare to reach this limit, doing so may indicate the need for a more efficient approach or cost reduction. Excessive sprites can degrade performance, potentially causing lag in real pin colorizations—so consider the impact on your real pin friends!
















