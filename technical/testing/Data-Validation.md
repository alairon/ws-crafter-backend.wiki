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
&nbsp;&nbsp;&nbsp;&nbsp;[PASS] Proceed to [B]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[FAIL] Proceed to [F]<br>
&nbsp;&nbsp;[B] The string will be passed into a regular expression to determine if it's in the correct format.<br>
&nbsp;&nbsp;&nbsp;&nbsp;[PASS] Proceed to [C]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[FAIL] Return `false`<br>
&nbsp;&nbsp;[C] Check if the `month` is 2 (February)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[TRUE] Proceed to [C1]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[FALSE] Proceed to [D]<br>
&nbsp;&nbsp;[C1] Check if the `year` is a leap year.<br>
&nbsp;&nbsp;&nbsp;&nbsp;[TRUE] Proceed to [C2]<br>
&nbsp;&nbsp;&nbsp;&nbsp;[FALSE] Proceed to [C3]<br>
&nbsp;&nbsp;[C2] Check if `day` is less than 30<br>
&nbsp;&nbsp;&nbsp;&nbsp;[TRUE] Return `true`<br>
&nbsp;&nbsp;&nbsp;&nbsp;[FALSE] Return `false`<br>
&nbsp;&nbsp;[C3] Check if `day` is greater than 28<br>
&nbsp;&nbsp;&nbsp;&nbsp;[TRUE] Return `false`<br>
&nbsp;&nbsp;&nbsp;&nbsp;[FALSE] Return `true`<br>
&nbsp;&nbsp;[D] Check if `month` is set to either 4, 6, 9 or 11 (they have 30 days in a month)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[TRUE] Proceed to [D1]<br>
&nbsp;&nbsp;[D1] Check if `day` is greater than 30<br>
&nbsp;&nbsp;&nbsp;&nbsp;[TRUE] Return `false`<br>
&nbsp;&nbsp;&nbsp;&nbsp;[FALSE] Return `true`<br>
&nbsp;&nbsp;[F] Return `false`<br>
**Returns**: `true` or `false`, depending on if it passes as a valid date.
