# A Bunch of Objects from a Single Class

_This is due by class on Monday (April 3rd)_

For your homework this week, develop a piece that is creates and manages 500 dynamic objects, created from a single class.

-	Your class should include both parameters & functions
-	The functions should cause the object to do something
-	This sketch does not necessarily need to be interactive for the user
-	Your class should be written in a separate `.js` file that you link to from your `index.html`
    -	Your index you will need to include the line; `<script language="javascript" type="text/javascript" src="./relativePathToMyClassFile.js"></script>`
    -	This should occur before the line that pulls in the `sketch.js` file.
    -	As such, you directory should look something like.

```bash
.
├── index.html
├── myClass.js
├── sketch.js
└── libraries/
    └── p5.js
```


-	You will need to use an array to manage the group of objects
-	For additional practice, you should also have at least one additional function defined in your sketch. A simple example would be to create an additional function that renders the background and any other background like elements. This function could take an argument that causes these elements to change as well. Alternatively, this function could be a math function.


#### Suggested Workflow

Here is a suggested work flow for your sketch this week

- Make one single object with just variables.

```js
// Create an object with pre-defined parameters and functions
var myObj = {
    param1: value,
    param2: value,
    func1: function(){
        // reference a parameter in THIS object
        this.param1++;
    },
    func2: function(){
        // Do something
    },
}

// Add a parameter to the object
myObj.param3 = newValue;

// Add a new function to the object.
myObj.newFunc = function(arg1, arg2){
    // do something
};

// get a parameter value
myObj.param1;

// Call a function
myObj.newFunc(3, 9);
```

- Put one or more functions in the object.
- Try manually making two objects.
- Duplicate the object using an array and make as many as you like!
- In the end the goal is to have code in `draw()` that only makes calls to objects.  Something like:

```javascript
function draw() {
  	background(0);

	// A single object
	apple.chop();
	// Another object
	orange.peel();

	// Calling a function on all of the objects in an array
	for (var i = 0; i < grapes.length; i++) {
		grapes[i].pluck();
	}
}
```

## Additional Resources

Additional material that you can review about objects & arrays.

- [Videos 6.1-6.5](https://vimeo.com/channels/learningp5js/141211396) cover more about objects, arrays, and the constructor function.
- Getting Started with p5.js chapters 10-11 also cover the same material (In the repo).


<br />


# SUBMISSIONS

- Brooke Swenumson [Github Directory](https://github.com/Bswenumson/191-work/tree/master/Hw-8), [Live Sketch](https://bswenumson.github.io/191-work/Hw-8/)
- Conner Kruger-Morrison [GitHub Directory](https://github.com/Noblekrug/191-work/tree/master/Hw-8), [Live Sketch](https://Noblekrug.github.io/191-work/Hw-8/)
- Lindsey Sewell [Github Directory](https://github.com/lindseysewell/191-work/tree/master/homework-8), [Live Sketch](https://lindseysewell.github.io/191-work/homework-8)
- Dylan Belcourt [Github Directory](https://github.com/DylanBelcourt/mart191/tree/master/HW8), [Live Sketch](https://dylanbelcourt.github.io/mart191/HW8/)
- Jo Curtis [Github Directory](https://github.com/SJoCurtis/191work/tree/master/HW-8),[Live Sketch](https://sjocurtis.github.io/191work/HW-8/empty-example/)
- Ryan Stipe [Github Directory](https://github.com/SNGmagician/CC191-Work/tree/master/HW-08-Assignment),[Live Sketch](https://sngmagician.github.io/CC191-Work/HW-08-Assignment/index.html)
- Audra Searcy [Github Directory](https://github.com/Audie-12/191-work/tree/master/HW-8), [Live Sketch](https://audie-12.github.io/191-work/HW-8)
- Gabrielle Tusberg [Github Directory](https://github.com/GabrielleTusberg/191-work-/tree/master/HW8), [Live Sketch](https://gabrielletusberg.github.io/191-work-/HW8)
- Ike Zahn [Github Directory](https://github.com/irzahn/191-work/tree/master/hw-8), [Live Sketch](https://irzahn.github.io/191-work/hw-8)
- Luke Boyd [Github Directory](https://github.com/lukedevour/MART191/HW8), [Live Sketch](https://lukedevour.github.io/MART191/HW8)
- Lane Healy [Github Directory](https://github.com/LaneHealy/Lane-s-repository/tree/master/HW-08), [Live Sketch](https://LaneHealy.github.io/Lane-s-repository/HW-08)
- Sean Weber [Github Directory](https://github.com/sweber20/191/tree/master/HW-8/empty-example), [Live Sketch](https://sweber20.github.io/191/HW-8/empty-example)
- Will Baxter [Github Directory](https://github.com/willbaxter/191-work/tree/master/HW-8), [Live Sketch](https://willbaxter.github.io/191-work/HW-8)
- Jeremy Johnson [Github Directory](https://github.com/LloydProductions/MART--191/tree/master/HW-8), [Live Sketch](https://lloydproductions.github.io/MART--191/HW-8)
