# Self-Portrait, Monster, or Character Drawing



For your first assignment in p5.js, you are to draw a _something_. This could be a;

- Self-Portrait
- Monster
- Character

#### Deadlines

_You are to be as complete as you possibly can by Monday, Feb. 13th in class._

_The final deadline is Wednesday, Feb. 15th before class._



# Instructions for how to do so

In order to complete this project you are going to need to start working in p5.js!


#### 1. Directory and File Setup

So, if you have not already done so, please download the ["complete library" of p5.js pack](https://p5js.org/download/).

Next, you should unzip the library, open up the directory, and navigate down until you see the "empty" example directory.

Copy this directory to your "191-work" git repo directory. Then, copy this directory again, and relabel is "HW-3".

Finally, open the "HW-3" directory in atom, or you text editor of choice. To do this, you can;

- Drag the folder from finder to the atom icon (mac only).
- In atom, under file, select, "open folder", then navigate to and select "HW-3".
- From PowerShell or terminal, navigate to the directory, then type `atom .`. (This assumes you installed atom as an "administrator" on windows, or "installed command line tools" on mac via the "Atom" dropdown menu.)

You should then click on `sketch.js`, and see an empty sketch file, as in the picture below, showing the empty sketch file, "HW-3" directory, and additional p5 files.

![Example of HW-3 open in Atom](imgs/atom_hw3.png "Example of HW-3 and directory structure, open in atom")


#### 2. Add a `README.md`

In this `HW-3` directory, you should also include your `README.md` file for the assignment.

You can do this by right clicking on the directory in atom and selecting "new file". Label it accordingly.

You may also want to add a "New Folder" and label it as `imgs`.

In this folder, I would suggest you store screen shots of your progress made throughout the assignment. This way you can add them to your readme.md and discuss them in your written report.

Your final directory structure should look like the following in atom. ![File and directory tree structure in atom for HW-3](imgs/finalTreeSturc.png "File and directory tree structure in atom for HW-3")


#### 3. Setting up Atom (optional)

If you want extra help from atom you should download the following packages. To do this, you will need to open up preferences ('cmd + ,' macOS, 'cntrl + ,' windows).

Then navigate to the "install" tab.

There you will search for "p5", which should return two p5 related packages;

- p5xjs-autocomplete
- p5js-snippets

Click "install" on both of these.

![Example of package search for p5 in atom](imgs/packageSearch.png "Example of package search for p5 in atom").

You should then also search for and install "linter-eslint" & "linter-jshint", which will try to show you code errors as you work.


#### 4. Making your sketch.

To make you sketch, you will only need to adjust and work in the "sketch.js" file. You will likely need to do the following (_read:_ you will need to).

1. Create a canvas for your sketch to get drawn to.
2. Add a background color on which to draw you character.
3. Use `translate()`, `push()`, and `pop()`, to easily move shapes around.
4. Use ["2D primitive shape"](https://p5js.org/reference) functions;
    - `ellipse()`
    - `line()`
    - `arc()`
    - `quad()`
    - `rect()`
    - `tri()`
![Image of shape functions on the reference page of p5.js](imgs/p5-2dshapes.png "Image of shape functions on the reference page of p5.js")
5. Use comments to let yourself, and me, know what you are doing (or trying to do).
6. Use `text()` to label and "sign" the portrait of your character.


#### 5. Look at your work

In order to check your work as you develop your self-portrait, you will need to open the `index.html` file in a browser. As you make changes to the `sketch.js` file, you will need to;

1. save the sketch.js file.
2. Re-load the index.html in your web browser.


#### 6. Commit your final changes and push

Throughout your development process, you should stage, commit, & push your work at important markers. Remember, this helps you not lose work, and also to be better able to talk about your process later by reviewing your own work and commit messages.

When you are finished with your sketch, you will need to stage, commit, & push all of the changes to your GitHub.com repo.


#### 7. Make your repo a live site.

In order make your sketch available publicly, we need to tell github to make your repo available as a live website. DO the following to do this;

1. Navigate to GitHub.com in a browser.
2. Select your repository.
3. Select the "settings" tab for your repo. ![Settings tab in github repo](imgs/gitHubSettingsTab.png)
4. Scroll down to where it says "GitHub Pages".
5. Under "Source" change it from "none" to "master". ![Example of how to make a repo a github pages site.](imgs/selectorForGHPages.png "Example of how to make a repo a github pages site.")
6. Then click "save".
7. In a literal minute or two (as in, you must wait a few moments), refresh the page, and then there should be a green bar, showing you the URL for your new live site! This is your "base url". ![How to get the base URL for your site](imgs/ghPages_URL.png "How to get the base URL for your site")

8. When you click this link, nothing will happen, because you do not have an index.html in the top level of your github repo's directory.
**Instead**, you should copy this link and paste it into a blank text document (or even your readme.md for this week).
![Showing the Base URL from the GitHub repo settings in a Text Document](imgs/baseURLTextDocument.png)

9. THEN, simply add the name of your HW-3 directory to the end of the url. It should look something like `https://your-github-username.guthub.io/191-work/HW-3`.
10. Copy this URL and paste it into a browser. Assuming you have uploaded everything to github you should see your sketch!
11. Keep this link in your README.md and tell us what it is and where it will take us.


#### 8. Add the final content to your README.md

When you are finished, you should also finish writing about your experiences this week in your readme.md.

In this file, you should discuss what you set out to do, what references you utilized, what worked, what didn't work, and any discoveries/breakthroughs you had.

If you have any images you want to include, add a new directory labeled `imgs/`. Place these images in there, and note that your relative URL in your readme would be `![example image url](imgs/myImage.png)`.


#### 9. Submit you HW

To submit your homework, you will need to edit this file and add two links. The first is a link to the top-level directory for your HW-3 in your github repo.

The easiest way to get this, is to open your repo, navigate to your HW-3 directory and then copy the link. It will likely look something like; `https://github.com/your-github-username/191-work/tree/master/HW-3`
![Example of how to select the HW-3 repo link](imgs/hw3repoLink.png)

You will also need to include the link for your live hw sketch/page.

These should be added on a single line, as links following your name. Please see the "Michael Musick" example below. (You may want to copy that line, and alter it).


# Optional Videos to Watch

- [Uploading your sketch](https://vimeo.com/137501397)
- [Drawing Shapes](https://vimeo.com/137979314)
- [Color Basics](https://vimeo.com/137979312)



# SUBMISSIONS
_Please Submit Your HW Below_

- Michael Musick; [GitHub Directory](https://github.com/Montana-Media-Arts/191_CreativeCoding/tree/master/hwExamples/HW-3), [Live Sketch](https://montana-media-arts.github.io/191_CreativeCoding/hwExamples/HW-3/)
- Dylan Belcourt [GitHub Directory] (https://github.com/DylanBelcourt/mart191/tree/master/HW3-Monster) [Live Sketch] (https://dylanbelcourt.github.io/mart191/HW3-Monster)
- Luke Boyd [GitHub Directory](https://github.com/lukedevour/MART191/tree/master/HW3) [Live Sketch](https://lukedevour.github.io/MART191/HW3)
- Sean Weber [Github Directory](https://github.com/sweber20/191/tree/master/HW-3), [Live Sketch](https://sweber20.github.io/191/HW-3)
- Jo Curtis;[Github Directory](https://github.com/SJoCurtis/191work/tree/master/HW-3), [Live Sketch](https://sjocurtis.github.io/191work/HW-3/) 
- Victoria Thomas; [Github Directory](https://github.com/courtneythomas50/191-work/tree/master/HW-3), [Live Sketch](https://courtneythomas50.github.io/191-work/HW-3/)
- Alex Schuler [GitHub Directory](https://github.com/Marahute/191-work/tree/master/HW-3), [Live Sketch](https://marahute.github.io/191-work/HW-3/)
- Jeremy Johnson [GitHub Directory](https://github.com/LloydProductions/MART--191/tree/master/HW-3), [Live Sketch](https://lloydproductions.github.io/MART--191/HW-3)
- Audra Searcy [Github Directory](https://github.com/Audie-12/191-work/tree/master/HW-3), [Live Sketch](https://Audie-12.github.io/191-work/HW-3)
- Lindsey Sewell [Github Directory](https://github.com/lindseysewell/191-work/tree/master/homework-3), [Live Sketch](https://lindseysewell.github.io/191-work/homework-3/)
- Brooke Swenumson [GitHub Directory](https://github.com/Bswenumson/191-work/tree/master/Hw-3), [Live Sketch](https://bswenumson.github.io/191-work/Hw-3/)
- Isaac Zahn [GitHub Directory](https://github.com/irzahn/191-work/tree/master/hw-3),[Live Sketch](https://irzahn.github.io/191-work/hw-3/)
- Ryan Stipe; [GitHub Directory](https://github.com/SNGmagician/CC191-Work/tree/master/HW-03-Assignment),[Live Sketch](https://sngmagician.github.io/CC191-Work/HW-03-Assignment/)
- Will Baxter [Github Directory] (https://github.com/willbaxter/191-work/tree/master/HW-3), [Live Sketch] (https://willbaxter.github.io/191-work/HW-3)
- Lane Healy [Github Directory] (https://github.com/LaneHealy/Lane-s-repository/tree/master/HWv2-03/empty-example) [live sketch] (https://lanehealy.github.io/Lane-s-repository/HWv2-03/empty-example/)
- kevin lopez [Github directory](https://github.com/kaylobro/mart191/tree/master/hw3), [livesketch](https://kaylobro.github.io/mart191/hw3/)
- Gabrielle Tusberg [github directory](https://github.com/GabrielleTusberg/191-work-/tree/master/HW-3), [Live Sketch](https://gabrielletusberg.github.io/191-work-/HW-3/)
- Conner Kruger-Morrison [GitHub Directory](https://github.com/Noblekrug/191-work/tree/master/Hw-3), [Live Sketch](https://noblekrug.github.io/191-work/Hw-3/)