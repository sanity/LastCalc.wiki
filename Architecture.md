I'll structure the description of [LastCalc](http://lastcalc.com/)'s architecture by going through a typical user interaction with LastCalc, and describe the parts of the code involved at each stage.  This documentation assumes familiarity with Java.

1. [[Initial Page Render]] - What happens when the user visits the lastcalc website
1. [[Help Panel]] - Creates the tutorial to the right of the page
1. [[Tokenizer]] - Turning a string into a set of tokens
1. Parsing
    1. [[Parsing Overview]] - The basic principles behind LastCalc's parsing mechanism
    1. [[Sequential Parser]] - The nice-and-simple high level interface to LastCalc's parser
    1. [[Parsers]] - So what exactly figures out that 2+2=4?
    1. [[Parser Pickers]] - Efficiently finding the appropriate parser for a given list of tokens
    1. [[Backtracking Parse Engine]] - The heart of LastCalc
1. JavaScript user interface
    1. [[Syntax highlighting]]
    1. [[AJAX worksheet refresh]]