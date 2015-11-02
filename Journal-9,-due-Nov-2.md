# journal 9: read 10PRINT ch. 10 and ch. 25, PDF is free here: http://10print.org/
- what is the function of the "10" in the 10PRINT code, why is it there? why do we NOT use similar practices today?
- what does the "1" in "RND(1)" of the 10PRINT code do, why is it there?
- what is an "esoteric programming language", and why do they exist?

***
10 in 10 print served as a method to number lines. It made adding code between lines much easier and without the need to renumber. We do not use this method anymore thanks to the introduction of the RENUM and RENUMBER Commands. The “1” in RND(1) Serves as a token. This token is passed in RND which creates a number based off the current seed and will always be the same. Esoteric languages are languages that exist primarily to show off methods to program that go beyond the norm.
-Luciano Del Valle
***
10 in 10 print means the line number. It is an increment of 10 in BASIC, which the most conventional starting line number. This method is not being used now because the RENUM or RENUMBER command is in used instead.

In "RND(1)" 1 is the argument of the current seed, and it will always produce the same number in any Commodore C64 code.

Esoteric programming language is used to test the limit of programming language design, and comment on programming languages themselves.

--Edwin Li
***

* The function of the “10” is to number lines in increments of 10, which allows for additional lines to be inserted with ease without renumbering. We no longer use this practice because we now have a RENUMBER or RENUM command. 
* When RND is given any positive value as an argument, it produces a number using the current seed. RND(1) is invoked immediately after startup because of this and will always produce the same result. 
* An esoteric programming language is a language that tests the limits of programming languages design by attempting to make the language itself more aesthetically pleasing. They exist to attempt to explore different areas of programming, like minimalism or artistic depictions of code. 

~Alexis Z

***
Conventionally, the number 10 is the starting line number in BASIC. The purpose was to number lines in increments of 10. This “allows for additional lines to be inserted more easily if the need arises…the lines after the insertion point will not have to be renumbered, and references to them…will not have to be changed.” (10 Print 8). We do not use similar practices today because extensions to BASIC later added a RENUMBER or RENUM command that would automatically redo the numbering in increments of 10. Placing a “1” in the RND() function as its argument allows it to produce the same result assuming it was invoked immediately right after startup or before other RND() calls. An esoteric programming language is a programming language that does not focus on with aesthetic properties. These languages “test the limits of programming language design and comment on programming languages themselves.” (10 Print 58). 
-Kevin Kong

***
The number 10 is used in this line of code because as stated, " Numbering lines in increments of
10, rather than simply as 1, 2, 3"(p.8) It is there because this allows for additional lines to be inserted more easily into the program to modify. So there would be no problems for that. This practice or other similar ones are no longer or rarely in use because there now RENUM and RENUMBER commands which automatically redo the increments in 10. Also because it was convention, but other increments such as 8 can be used.

The "1" in the RND(1) is because whenever RND has a positive value as its argument, it immediately runs at startup and produces a number using the current seed. The number will always be the same and this produces a complex pattern that is always the same.

Esoteric languages are languages that are more focused on testing "the limits of programming language design and comment on programming languages themselves."(p.50)
-Jonghun(Peter) Pak

***

The “10” in the 10PRINT Code functions as the starting line number in the BASIC programming language. In addition to this, the lines increase in increments of 10. The reason behind this is because it would easier to insert additional lines if there is any need to change the code. A later update added “some extensions to this BASIC later provided a RENUMBER or RENUM command that would automatically redo the line numbering…”, thus eliminating the need to use the number 10. Taking this a step further, if we look at QBasic and Visual Basic today, we see that we don’t even need line numbers, and they can implement a “label” to be associated with the intended target instead of an actual line number, which can be hard to remember at times.
The “1” in the RND(1) of the 10PRINT code “produces a number using  the current seed,” which in this case, is the seed is the argument 1 that is passed in. By this token, when RND(1) is “invoked immediately after startup” or before any calls to RND, it will always produce the same result. The result is the value “0.185564016,” no matter which Commodore 64 is used.  
An “esoteric programming language” is essentially a language which defies the normality we see in most programming languages and implements a design, which is found by analyzing the syntax, which typically fits a certain aesthetic. Typically they are created to “amuse” users—hence they are mostly jokes and are not meant to be programmed in. They are just there to show the limits of computation by implementing silly ideas. In the reading, they mention the PATH language. The point of these languages is to provide a “minimalistic” experience, as Michael Mateas and Nick Montfort put it. Sometimes these languages are too minimal and only provide a certain amount of commands, which are typically used in a certain frequency to complete specific tasks. My favorite esoteric language is ArnoldC, which uses lines from Arnold Schwarzenegger movies as the syntax for the language. 
--Jeton Koka


***

10 in 10 print serves as the line number, which in BASIC was increased  in "increments of 10" to make it easy to add lines between existing lines.(page 8) It is no longer used because of the RENUMBER and RENUM functions which automatically renumber lines in increments of ten.
The 1 in RND(1) causes RND to produces a random number between 0 and 1 using the current seed, which will always result in the same value being obtained no matter what commodore 64 is used.
Esoteric programming languages are languages designed with aesthetic properties in mind, and exist to "test the limits of programming language design and comment on programming languages themselves".(page 58)
  - Brian Kravets


***

It was a common programming style, to leave gaps between line
numbers, simply to be able to insert another code between existing lines.
In this case, the programmer did not need to renumber the existing lines,
but could write the new line of code for example in line 25.
It is not used anymore, because there are now RENUM / RENUMBER commands, which
automatically redo the line numbering.

RND(1) usually generates a random number between 0 and 1. In this case,
using the current seed, the result will always be the same, no matter 
which Commodore C64 is used.

Esoteric programming languages "test
the limits of programming language design and comment on programming
languages themselves". 

Ingo Fisch

***

* The number 10 serves as an increment. Most code in BASIC starts with 10 because it is easier to add lines in between if you have increments of 10 rather than increments of 1.
* Using 1 in the function RND returns a number using the seed (in this case, the number 1). "Since the sequence is deterministic, the pattern produced by the 10 PRINT program, when run before any other invocation of RND, is a complex-looking one that is always the same."
* Esoteric languages exist to "test the limits of programming language design and comment on programming languages themselves." They are made by programmers who "choose to reject the values of clarity and efficiency in programming in favor of other values" and are made with their own aesthetic properties.

-- Michelle Grossman

***
"10" functions as a way to start numbering lines in code and to increment the line numbers by 10. It is not used now because people use the RENUM or RENUMBER command to do the numbering.

"1" functions as a token that is passed into RND (RND(1)), which produces a number from the current seed that will always be the same. This number creates a "complex-looking" pattern that will always be the same (14).

Esoteric programming languages are languages that show off different ways to program that go beyond the standard conventions. A majority of them are useless but they do push the limits of programming in general by doing normal things differently.  

-Timothy Seid

***
The function of 10 allows additional lines to be added to the program during the development process. In the past, it was common for programs to begin on line 10, and it was the conventional starting line number in BASIC. The number lines would be in increments of 10. This method is no longer used because they aren't necessary. With "labels" being in the target line, it is no longer necessary to have the line number to call upon that function: Labels have replaced lines- the number lines are used more for editing and organizational purposes now. 


Rnd is a function that does not return a string. It takes a numeric argument and returns a number. RND(1) is a position value and it produces a number using the current seed (14). It is invoked immediately after startup, or before any other invocation of RND. It always produces the result: 0.185564016 (14). 

An "esoteric" programming language is regarded as a language that "tests the limits of programming language design and comment on programming languages themselves". It was invented by programmers that wanted a language with their own aesthetic properties (58). Path is an example of an "esoteric" language. 

Katalina Park

***

The “10” in the 10PRINT code is more for human readability. It just tells the person writing the code and the person reading the code that this line of code is line 10. It is for readability and better seeing the entirety of the code. We do not write the number of the line because code is no written digitally where workspaces keep track of your line and you can change the form of the code anytime.

The 1 seems to be a deciding factor on which algorithm the function RND() will use to generate the random numbers. So it generates the same sequence of random numbers every time.

Esoteric languages are other programmers attempting to make a new language for their own aesthetic desire. These languages test the limits of programming languages/programmers. They implement a workflow that is different from normal languages, but may be considered minimalist compared to normal workflows.

----Ife Lawal

‘10’ was to serve the purpose of numbering lines in increments of 10 so that, should the situation present itself, one can insert or remove lines with ease. The RENUM or renumber command made the 10’s vestigial as we can now just jump to lines and edit with little to no effort at all. 

RND or the random function produces a random number based on the seed and that the number inserted by the user was positive. The automatic behavior of RND is to seed to 1 after startup to develop a consistency. 

Esoteric languages are designed to test other programming languages. They focus on commenting on the languages themselves and the design of the programming language. 

-- Dylan Shaban

***

10 in 10PRINT represents the line number of the code, which was used for people to see which lines of code are being called and easier for people to find a line or share it with others. It is no longer being used because RENUM  or RENUMBER command does the same thing without having to type it and we can jump to these lines.

The 1 in RND(1) is the seed of the code, which corresponds to what number will be output. Basically if RND(1) is called, it will give 0.1855 always. The random number spawned will be based on the current seed.

Esoteric languages  is used to test the limits of programming languages and is made in correspondence to the programmer's aesthetic properties. 

--Kevin Peng

---