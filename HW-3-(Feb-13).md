# Self-Portrait, Monster, or Character Drawing

For your first assignment in p5.js, you are to draw a _something_. This could be a;

- Self-Portrait
- Monster
- Character


## Instructions for how to do so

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

#### 2. Setting up Atom (optional)

If you want extra help from atom you should download the following packages. To do this, you will need to open up preferences ('cmd + ,' macOS, 'cntrl + ,' windows).

Then navigate to the "install" tab.

There you will search for "p5", which should return two p5 related packages;

- p5xjs-autocomplete
- p5js-snippets

Click "install" on both of these.

![Example of package search for p5 in atom](imgs/packageSearch.png "Example of package search for p5 in atom").

You should then also search for and install "linter-eslint" & "linter-jshint", which will try to show you code errors as you work.


#### 3. Making your sketch.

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


#### 4. Look at your work

In order to check your work as you develop your self-portrait, you will need to open the `index.html` file in a browser. As you make changes to the `sketch.js` file, you will need to;

1. save the sketch.js file.
2. Re-load the index.html in your web browser.


#### 5. Make your repo a live site.

In order make your sketch available publicly, we need to tell github to make your repo available as a live website. DO the following to do this;

1. Navigate to GitHub.com in a browser.
2. Select your repository.
3. Select the "settings" tab for your repo. ![Settings tab in github repo](imgs/gitHubSettingsTab.png)
4. Scroll down to where it says "GitHub Pages".
5. Under "Source" change it from "none" to "master". ![Example of how to make a repo a github pages site.](imgs/selectorForGHPages.png "Example of how to make a repo a github pages site.")
6. Then click "save".
7. In a literal minute or two, refresh the page, and then there should be a green bar, showing you the URL for your new live site! This is your "base url". ![How to get the base URL for your site](imgs/ghPages_URL.png "How to get the base URL for your site")


#### 6. Make a README.md

When you are finished, you should add a `README.md` to the same directory you were working in.

In this file, you should discuss what you set out to do, what references you utilized, what worked, what didn't work, and any discoveries/breakthroughs you had.

If you have any images you want to include, add a new directory labeled `imgs/`. Place these images in there, and note that your relative URL in your readme would be `![example image url](imgs/myImage.png)`.
