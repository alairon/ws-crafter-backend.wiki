[![home icon](img/text-16px/home.svg) Home](home) ➤ [![book-open icon](img/text-16px/book-open.svg) Technical Details](Technical-Details) ➤ ![check-circle icon](img/text-16px/check-circle.svg) Data Validation

This page will go over the methods used to test data that is passed in.

The testing framework is written using Mocha/Chai. You can invoke a test at any time by typing `npm test` into the console. The testing files are located in the `test/` folder of the root directory.

# Data Validation
These functions were created to reduce the probability of a user (hopefully) unintentionally sending over incorrect data before it gets placed into the database. It also serves as a way to validate the data so that it adheres to the data type it was assigned to (e.g. checking if the data received is a number when we expect a number).

JavaScript isn't picky about the data type that is passed into a function, we need to be extra careful that the data is the type we're expecting. As such, we will assume that everything passed in is an object unless we can prove otherwise.

## Internal Functions
These functions cannot be accessed externally, and used for other functions within the file.

### isNull(object)
Checks if the object passed in is of type `null`.<br>
Returns `true` if the object is `null`. Returns `false` for anything else.

### isUndefined(object)
Checks if the object passed in is assigned as `undefined`.<br>
Returns `true` if the object is assigned as such. Returns `false` for anything else.

## Functions
These functions are exported and can be used via a require call. Keep in mind that the backend is written following the CommonJS specification.

### isEmpty(object)
**Purpose**: Encompasses both the `isNull` and `isUndefined` functions listed above.<br>
**Method**: Sends the object to the `isNull` and `isUndefined` functions. Returns an OR operation of the results from both functions.<br>
**Returns**: `true` if the object is either `null` or `undefined`. Returns `false` otherwise.<br>

### isObject(object)
**Purpose**: Checks if the object really is an object.<br>
**Method**: Compares the object with a `typeof({})`. JavaScript considers an empty set to be an object.
**Returns** `true` if it is. Returns `false` otherwise.

### isNumber(object)
**Purpose**: Checks if the object is a number.<br>
**Method**: Compares the object with a `typeof(2)`. `2` can be replaced with any arbitrary number.<br>
**Returns**: `true` if it is. Returns `false` otherwise.
This function will also return `false` if the object is a `NaN` (Not a Number), despite JavaScript identifying `NaN` as a number.

### isBoolean(object)
**Purpose**: Checks the object if it is a boolean.<br>
**Method**: Compares the object with `typeof(true)`.<br>
**Returns**: `true` if it is. Returns `false` otherwise.

### isString(object)
**Purpose**: Checks if the object is a string.<br>
**Method**: Compares the object with a string.<br>
**Returns**: `true` if it is. Returns `false` otherwise.

### isValidDate(object)
**Purpose**: Checks the object if it is a Gregorian calendar date in the YYYY-MM-DD format. The object must also be a string.<br>
**Method**: <br>
&nbsp;&nbsp;[A] The function will check if the object is a string.<br>
&nbsp;&nbsp;[B] The string will be passed into a regular expression to determine if it's in the correct format.<br>
&nbsp;&nbsp;[C] Both cases pass -- it's a valid string in the correct format.<br>
**Returns**: If function reaches [C], it returns `true`. It returns `false` if it failed at either [A] or [B].<br>
**Limitations**: It will correctly determine if the month has 28/29/30/31 days or take into account of leap years.
