# MRHenniger_JS_Utilities
 Utilities for HTML/CSS/JS written by Mike R Henniger

This is a collection of utilities written me, Mike Henniger, to make working with vanilla JS and avoid bloated 
frameworks with frequent updates which make hobby projects difficult to keep current.

I originally wrote some of these utilities in JavaScript (see some files with _Original in the name), but this seemed a 
good project with which to build my TypeScript chops. So I am refactoring EVERYTHING.  This is a work in progress.

Most of the utilities a quite simple wrappings of standard functions, but are often done in a way to support the 
chaining of functions calls like "let trimmedLength = mystring.trim('abc').length();".  Also you may want to check out
the Promises class which takes a fresh approach on promises making them much more useful.

These classes are being tested in another project (not yet available to you on GitHub), and will be augmented with new
functionality in the future.  I would be interested to hear what you have to say about what you see here.  Constructive 
criticism is always well received.  And suggestions or requests for new functions and behaviors are encouraged.

Regards,
Mike Henniger
https://www.linkedin.com/in/mikehenniger/



Revision log...

V21 - Jan 1 - Components now has only one object for each component.  Creating a component from JavaScript, or attaching
              to an existing one, returns the element in the page instead of a second object with its own state.
            - Added the function __escape to Components, to make text safe to place in HTML.  Tests added.

V20 - Jan 1 - Bug fixes in Components.  Moving a component in the page no longer deletes it, and the component name is no
              longer ignored.
            - Bug fix in Dom.  innerHTMLAppend and innerHTMLPrepend no longer rebuild the existing content.  Tests added.

V19 - Jan 1 - Added the static function declare to Components.  Each component can now declare its own tag with the
              browser, with one line at the end of its file (i.e. CenterText.declare('center-text');).  Tests added.

V18 - Jan 1 - Bug fix in Promises.  When wrapping a native promise, a timeout was not triggering the catch handlers, and a
              late result was not ignored.  Fixed.  Tests added.

2027: Happy new year!!!

V17 - Dec 31 - Bug fix in Strings::jsonStringify.  String values were not being escaped, so double quotes, backslashes
               and line breaks were producing invalid or misread JSON.  Fixed.  Tests added.

V16 - Dec 31 - Bug fix in the Times constructor.  It was not properly handling a Date instance. Fixed.  Test added.

V15 - Jan 11 - Components refactor.  Add construct functions.

V14 - Jan 11 - Added addHandlers function to Components.  This allows new handlers to be added to components dynamically
               rather than as a fix defined set in the component definition.
             - Also fixed a bug in the Dom att() function.  There was no default value on the second parameter.  Do not
               know how this worked before.
             - Added a hasAtt (has attribute) function to Dom.

V13 - Jan 3 - Some improvements to components.ts inspired by the development of the Binary Switch component.

2026:  Happy new year!!!!!!!

V12 - November 30 - Overhauled Component.ts to be based on web components.  Component.ts is considered to be work in
                    progress.
                    
                    Minor bug fix in Dom::innerHTMLAppend.  This should be a more true append rather than a replacement
                    of all dom components in that scope.
                    
                    Added functionality to Strings::random.  There is now a third parameter which allows you to provide
                    a string of seed characters.  If you do not provide that seed string you get the default character
                    set:  ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%&*_+-=:;<>?
                    
V11 - July 13    - Added component support function to Dom.  Also added new attributes function, atts, to Dom as well.
                   Strings has new function isJSON, isNumeric, number, lower and upper.

V10 - July 5     - Bug fix in Dom::find.  Now able to find tag elements.

V9 - July 4      - Added a new function "svg" to the dom utility, but this is only a prototype and is not ready for 
                   general use as it is coded for only a specific project for now.

                   Added new functions addAnimationEnd, removeAnimationEnd to support annimations.  There are no tests
                   in this repository, but have been tested in another project.

                   The Promises class has a memory element allowing it to store a piece of data for reference.
                   Previously this memory supported strings and numbers, but has now been expanded to include objects.

                   Added a length function to the strings class.

V8 - February 2  - Adding initial support for reactive components.  This is only a first draft and will take much more
                   development.

2025:  Happy new year!!!!!!!

V7 - November 17  - Adding support to Dom to allow for the insertion of SVG files into the dom.  Also added event
                    handling to the Dom class.  In addition create a new class, Files, which is intended to allow for 
                    the reading of local files accessible to the app, and files via URL.  THIS NEW CLASS IS STILL 
                    UNDERDEVELOPMENT AND SHOULD NOT BE TRUSTED!

V6 - October 27   - Adding a json file which includes a list of files available for use in other projects.

V5 - October 27   - Add the new class Times to provide the basis of date/time manipulation.  There isn't much to this
                    yet, and it should be expected that functionality will be added.

V4 - October 7    - Cleaned out some old now unneeded files.

V3 - October 7    - Added the new class Promises to provide extended functionality to the native Promise.  You can use
                    this like a stand Promise or use it as a flagging system where you can resolve and reject the 
                    promise directly.  It also includes a memory feature so the Promise can be linked back to a specific
                    item in a collection of items returned from a service.

V2 - September 29 - Added the new classes Dom and DomCollection to aid in the manipulation of the dom.  These 
                    utilities are intended to be a lightweight alternative to the JQuery library.  There isn't too much
                    to them yet, but they have been proven useful in another project.  I expect to develop them both 
                    further.  Look for the tests in test_dom.html for examples of how these utility classes may be used.

V1 - September 15 - First draft of the TypeScript version of my Strings class in strings.js.  Look for the tests in 
                    test_strings.html for examples of how these string utilities may be used.

V0 - September 13 - Just getting the original JS files under source control.  They won't make much sense without the 
                    tests to go with them.
