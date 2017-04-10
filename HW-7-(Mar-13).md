# HW 7 - Refactor a Sketch with Functions

_This is due by class on Monday (March 13th)_

For your homework this week, you are to take an old sketch and ["refactor"](https://en.wikipedia.org/wiki/Code_refactoring) it to leverage functions.

This means you are to take an old sketch, and use functions to simplify the code, or to make it more "readable". Ideally, each function, would encapsulate the most simple thing to do possible. To do this, you will take parts of your code that exist in the `setup()` or `draw()` loops, and move them into their own function definitions.

```javascript
/* EXAMPLE OF CALLING FUNCTIONS */
draw(){
    var der = myFunc(34, myVar1);
    myFunc2();
}

/* EXAMPLE OF DEFINING FUNCTIONS */
// Global Function Declaration
function myFunc(arg1, arg2){
    doSomethingWith(arg1);
    doSomethingWith(arg2);
    // or
    return arg1 + arg2;
}
// Static Function Declaration
var myFunc2 = function(){
    doSomething();
}
```

Feel free to extend your creative work as well, but know that the main goal of this weeks assignment is to practice defining, and calling functions.

## READ AND WATCH *(Optional)*

- Modularity: [video](https://vimeo.com/channels/learningp5js/139587733)
- Re-usability: [video](https://vimeo.com/channels/learningp5js/139587732)
- Return types: [video](https://vimeo.com/channels/learningp5js/139587730)
- Functions inside objects: [video](https://vimeo.com/channels/learningp5js/139587731)


# SUBMISSIONS

- Lindsey Sewell [Github Repo](https://github.com/lindseysewell/191-work/tree/master/homework-7), [Live Sketch](https://lindseysewell.github.io/191-work/homework-7)
- Sean Weber [Github Repo](https://github.com/sweber20/191/tree/master/HW-7/empty-example), [Live Sketch](https://sweber20.github.io/191/HW-7/empty-example)
- Will Baxter [Github Repo](https://github.com/willbaxter/191-work/tree/master/HW-7), [Live Sketch](https://willbaxter.github.io/191-work/HW-7)
- Gabrielle Tusberg [Github Repo](https://github.com/GabrielleTusberg/191-work-/tree/master/HW-7), [Live Sketch](https://gabrielletusberg.github.io/191-work-/HW-7); 
- Jo Curtis [Github Repo](https://github.com/SJoCurtis/191work/tree/master/HW-7), [Live Sketch](https://sjocurtis.github.io/191work/HW-5/empty-example/) 
- Ike Zahn [Github Repo](https://github.com/irzahn/191-work/tree/master/hw-7), [Live Sketch](https://irzahn.github.io/191-work/hw-7)
- Luke Boyd [Github Repo](https://github.com/lukedevour/MART191/tree/master/HW7), [Live Sketch](https://lukedevour.github.io/MART191/HW7)
- Jeremy Johnson [Github Repo](https://github.com/LloydProductions/MART--191/blob/master/HW-7/sketch.js), [Live Sketch](https://https://lloydproductions.github.io/MART--191/HW-7)
- Audra Searcy [Github Repo](https://github.com/Audie-12/191-work/tree/master/HW-7), [Live Sketch](https://audie-12.github.io/191-work/HW-7)
- Ryan Stipe [Github Repo](https://github.com/SNGmagician/CC191-Work/tree/master/HW-07-Assignment), [Live Sketch](https://sngmagician.github.io/CC191-Work/HW-07-Assignment/index.html)