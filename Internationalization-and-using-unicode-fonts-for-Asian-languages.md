As you know not all the world is using western characters to write. 
Chinese use ideograms which are divided in simplified Chinese and traditional.
In Hong Kong and other areas they speak Cantonese and in Saudi Arabia and other countries they use Arabic ideograms for writing. 

To solve that we decided to use a great component called: [Open Font Render](https://github.com/takkaO/OpenFontRender)

That has the marvelous ability to read a binary TTF font and draw the font, using your selected library as in our case Lovyan GFX or EPDiy, placing the pixels like a pencil over your display. Is a bit slower than having the fonts per-rendered in C on a certain size but is an amazing solution to the problem of writing non-western characters on your screen. 

![open font render](https://user-images.githubusercontent.com/2692928/195692914-07c998d1-4380-48c6-ace9-4630e29dc74b.png)

Because how you could do it with Adafruit graphics library? Well you can't. Adafruit GFX has no support for unicode characters. And also not many other GFX solutions that are thought to write with the classic alphabet. And here it comes **Open Font Render** to the rescue.

### But there is always a caveat

But of course that is not so easy. Because they are hundreds of ideograms in a language like Chinese and you are going to use only a few of them in your display.
![FontForge with NOTO](https://user-images.githubusercontent.com/2692928/195693397-0ff99fd2-1da7-4c6a-8c3a-4ca19b86ffa4.png)

So what you need to do as a first step is to create a subset TTF font with a font editor. And because I use Linux and will never downgrade myself to use a Windows App just for a task I found this amazing program: [Font Forge](https://fontforge.org/en-US)

![fontForge](https://user-images.githubusercontent.com/2692928/195694046-f0c4a4f0-8567-427e-b9e6-ceb02584e58f.png)

Which can do much more than open a TTF and let you open a new truetype to copy only what you need. It's a program where you can also design your own Font or Glyph that you want to use. Take that!
You can design your own vector font, and have it printed, on the size you select on any display.

Well let's not go through the branches like politicians, I will come back to my goal that is to explain how to make a subset of fonts that we want to use in our display. I simply started doing this 5 minutes after opening the Font Forge program:
I opened one big window to the right and a smaller with a new TTF to the left. 

In the big one I had Google Noto font open with hundreds of ideograms. In the left my own small font that I want to use for my goal of displaying the information I want on my panel.
And now comes the question: How are going to map this and what are you going to leave?
For example I wanted to leave 0->9 and A to Z along with ° degree sign, the dot . and other characters I want to display with the same font. But small a-z I won't use, for that I can use a western font, that at this time was much less appealing than Chinese ;)
But still make yourself aware that this is a slower way of writing that looks cool, but will also consume some time more battery, so you won't do it long if you care about consumption.

So there comes this critical point, when you have the right window, at almost full screen and you need to search for 10 ideograms. HOW TO?

### Unicode comes to the rescue

And here comes the thing. Font Forge, won't let you search by the character itself, let's say **日** which is sunday?
How the hell I can search for that in 20 pages that have hundreds of drawings which all look similar, but they are really not?
Well it comes that Font Forge has a tool to find a Glyph by their Unicode number. Which you will need to get online or with whatever means you have at hand. For example:

     日 U+65E5

sunday is U+65E5 (Which corresponds also with CSS notation if you do HTML)

so you can just go to the top menu: Edit -> 

And this is the result of the 1200*825 epaper display printed with chinese day of the week, month and temperature levels.
![epaper-station-in-chinese](https://user-images.githubusercontent.com/2692928/195693933-b05d0e5f-217f-4f8e-b2bf-c2241e3c74da.jpeg)
