Welcome to the valet wiki!

Here, I document all the learnings that took place in the course of building mini-projects

**Project: To generate artificial travel booking data**

Idea: The initial project idea was to build a set of functions that would generate artificial travel booking data. Each function would accomplish only one action.

Learning('s):

* Suppose a list `lst` consist of some objects (*where objects refer to strings*). I wanted to randomize the strings. 

*What I was doing wrong*: I kept assigning `random.shuffle(list)` to a variable. And it keep returning `None`.

Correct answer: To randomize a list of objects, do not assign it to a variable for `shuffle()` randomizes the given list in place. So simply write, `random.shuffle (list)` and it will work.
 
