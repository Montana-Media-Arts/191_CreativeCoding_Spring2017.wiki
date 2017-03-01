# HW 4 - Animation, Variables, Map, & MATH

_This is due by class on Wednesday (Feb. 22)_

## Create your first animated sketch!

Use the `draw()` function to create a sketch that changes over time! This sketch can take one of two directions;

1. You can create a character of some sort (similar to last week) that moves
2. You can create an abstract image that changes over time.

Remember, the key to creating a dynamic sketch is to have function arguments that change overtime, between subsequent iterations of the `draw()` loop.

### Specs:

This sketch should include (all of these):

- Obvious change over time (animation).
    - This means that the "meat" of your work will be in the `draw()` function.
    - You will need to use the `setup()` function to "setup" your sketch. This includes;
        - `createCanvas()`
- Your sketch should leverage variables to store data, alter data, and pass data around.
    - Remember, you use the `var` keyword to define a variable namespace.
    - Remember, variable naming conventions and style guides.
        - [w3schools variable tutorial](https://www.w3schools.com/js/js_variables.asp)
        - [multi-word conventions](http://javascript.info/draft/variable-naming)
    - Pay attention to "scope".
        - i.e. where you define a variable and how it is used.
        - Remember, variables defined outside of `setup()` and `draw()` are available globally.
        - Variables defined in scope and draw are only available to the function they are in.
        - Variables defined inside `draw()` will be reset every loop.
            - i.e. The following will result in 2 every time;
            ```javascript
            draw(){
                var incrementingNumber = 1;
                incrementingNumber = incrementingNumber + 1;
            }
            ```
- One element that changes over time, independently of the mouse (i.e. use variable math).
- One element controlled by the mouse.
    - `mouseX`
    - `mouseY`
    - You will also likely need to use `map()` to make the incoming mouse data appropriate for the sketch.
        - [Review the map function.](https://p5js.org/reference/#/p5/map)
- One element that is in relation to the canvas size.
    - You will need to use the `width` and/or `height` environment variables to do this.


You should also continue to use the skills, functions, and techniques presented in the previous week. This will be necessary to complete the assignment (but you will not be graded for the inclusion).

As always, include lots of comments about what each section, _does_, or is _trying to do_.


### READ AND WATCH _(Optional)_:

These are not required, just watch if you find them helpful!

-	[Variation basics: setup, draw, events, mouseX, mouseY](https://vimeo.com/channels/learningp5js/138327548)
-	[Create your own variables](https://vimeo.com/channels/learningp5js/138331676)
-	[map() function](https://vimeo.com/channels/learningp5js/138331801)




# SUBMISSIONS
_Please Submit Your HW Below_

- Gabrielle Tusberg [Github Directory](https://github.com/GabrielleTusberg/191-work-/tree/master/HW-4/emptyexample), [Live Sketch](https://gabrielletusberg.github.io/191-work-/HW-4/)
- Dylan Belcourt [Github Directory] (https://github.com/DylanBelcourt/mart191/tree/master/HW4), [Live Sketch] (https://dylanbelcourt.github.io/mart191/HW4/)
- Lindsey Sewell [Github Directory] (https://github.com/lindseysewell/191-work/tree/master/homework-4), [Live Sketch] (https://lindseysewell.github.io/191-work/homework-4/)
- Jo Curtis [Github Directory] (https://github.com/SJoCurtis/191work/tree/master/HW-4), [Live Sketch] (https://sjocurtis.github.io/191work/HW-4/empty-example/)
- Ryan Stipe [Github Directory] (https://github.com/SNGmagician/CC191-Work/tree/master/HW-04-Assignment), [Live Sketch] (https://sngmagician.github.io/CC191-Work/HW-04-Assignment/index.html)
- Victoria (Courtney) Thomas [GitHub Directory](https://github.com/courtneythomas50/191-work/tree/master/HW-4), [Live Sketch] (https://courtneythomas50.github.io/191-work/HW-4/)
- Luke Boyd [Github Directory](https://github.com/lukedevour/MART191/tree/master/HW4), [Live Sketch](https://lukedevour.github.io/MART191/HW4)
- Brooke Swenumson [Github Directory](https://github.com/Bswenumson/191-work/tree/master/Hw-4), [Live Sketch] (https://bswenumson.github.io/191-work/Hw-4/)
- Sean Weber [Github Directory](https://github.com/sweber20/191/tree/master/HW-4), [Live Sketch](https://sweber20.github.io/191/HW-4/empty-example)
- Jeremy Johnson [Github Directory] (https://github.com/LloydProductions/MART--191/tree/master/HW-4), [Live Sketch] (https://lloydproductions.github.io/MART--191/HW-4)
- Alex Schuler [Github Directory](https://github.com/Marahute/191-work/tree/master/HW-4), [Live Sketch](https://marahute.github.io/191-work/HW-4)
- Ike Zahn [Github Directory] (https://github.com/irzahn/191-work/tree/master/hw-4),[live sketch](https://irzahn.github.io/191-work/hw-4)
- Audra Searcy [Github Directory](https://github.com/Audie-12/191-work/tree/master/HW-4), /[live sketch](https://Audie-12.github.io/191-work/HW-4)