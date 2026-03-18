# Files
Reading files and writing to files is essential for most programs - it is how data is stored and retrieved. Fortunately Python has quite a few functions to help you do this and are mostly simple to use.

For you to do:

1. The chapter in Runestone that covers files, [Chapter 11](https://runestone.academy/ns/books/published/netnz_thinkcspy_winter26/Files/toctree.html) is the simplest most readable introduction that I have seen - please read it all. It also includes accessing files from the internet.NB this is Chapter 11 in the pdf.


# Modules
You should now be (more or less) familiar with the import statement that we sometimes use at the start of a program e.g. [Chapter 5](https://runestone.academy/ns/books/published/netnz_thinkcspy_winter26/PythonModules/MoreAboutUsingModules.html) has a great overview of this. Read through 5.2 - 5.6 before you attempt the problems below.

`import string`

`ss =  "Hello World! "`

`tt = ss.swapcase()`

`print(tt)`

This enables us to use some string methods (for example swapcase) that are not loaded by default. What you are actually doing is _importing the string module._

You can import lots of pre-made modules or even build one yourself. In our case, making a test module might be quite useful so that we cam import it wherever we need rather than having to copy the code.

## For You To Do:

1. Complete the problems for chapters 5 and 11 that can be found here: [Files and Modules Assignment - including reading](https://runestone.academy/assignment/student/doAssignment?assignment_id=265534).
1. Using Visual Studio Code - that you should have installed on your computer, create a new workspace, create in it a text file of 10 names, "names.txt", separate by commas and write function that opens the file and prints out the names.
1. As above but write code that writes the names of 5 animals to a file called "animals.txt"
1. Finally write code that adds 3 more names to the names.txt file.