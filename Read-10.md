## Read 10
### Call Stacks
This is the serious of functions that your program is going to call for. Callback functions can break that flow if they have some property they are waiting for.

### Error Messages
* Reference:
    * This is when you ask for a variable that doesn't exist or don't define one before it's used. Making sure that when you make a variable it need to have a keyword before it (~~var~~, let, or const).
* Syntax:
    * This comes from times where code is missing or has an extra symbol `( { [ , : = etc.`. Really any time the code is missing something it was expecting to be able to function. These errors often happen as the computer loads the file.
* Type: 
    * Using the properties of one data type on another that doesn't allow it. Most will throw errors others will lead to strange results. Adding Objects, forEach on ints, Subtracting arrays.
* Range:
    * These are most common with Arrays. This is when you are looking for an index that is outside the bounds of an array. Either a negative number of a number that is is larger then the length.

Just knowing what type of error you are having is very helpful to trying to fix code, The sooner you can identify the problem the sooner you can fix it as well.