## Read 12
### Components
Building off the last reading this is about how to refactor you code in to smaller reusable parts. To import an EJS file into another then you just add the `-` after the opening `%`. This tells EJS to look in another location for your information. Especially useful for cases like having a header or footer that is reused across multiple pages throughout a project. Also much like refactoring it allows you to break apart you code into modules that can be specialized for a specific purpose. In the case of my project all the information is stored inside an article tag. And having that code in one place means that we can use it on the results page as well as the saved books page.


What are your options for chaining these calls? Do you need a template page that has a bunch of different calls all in one or can you build them all separately then combine and send to the user?