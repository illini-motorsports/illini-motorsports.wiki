[This](https://github.com/outsideris/popularconvention) is a good place to start. It doesn't have anything specific to `c++` or `c`, but it can give you a good idea of the right way to go. If you're really bored, you can read [this](http://users.ece.cmu.edu/~eno/coding/CCodingStandard.html) as well.

# Commit Messages
Commit messages should be useful and descriptive so that someone else on the team knows what was done in the commit. Limit the first line to 72 characters. If you still have more information after that, end your sentence, hit enter twice, and start writing the rest of the message. Generally, commit messages should be written in the imperative. For example `Fix terrible bug.` or `Add awesome feature.`, instead of `Adding new thing` or `I fixed something.`. End your commit messages with a period. If the commit is a work-in-progress, add `WIP.` before your message. I know nobody wants to take the time to do this properly, but it will really make life easier for the whole team in the end.

[Example](https://github.com/flytenow/icarus/commit/6091d42e9136d3b50e20f5582f72c204d1a88bea)

# Coding Conventions
Overall use your best judgment and be consistent with your code. Usually what is taught in classes like ECE190 and ECE391 apply here as well. There's just a few things that must be consistent across the projects for future readability. That's the entire point of this. Future generations will reference this code and it's important to be well organized because it's very easy for information to be lost when there's a brand new team every four years.

All functions in the source files must be preceded by this header:
```
/*
 * int function(int param0, int param1)
 *
 * Description: This is the description of the function. Please make this full sentences with correct punctuation.
 *              The explanations for the "Input(s)" and "Return Value(s)" can be treated like a bulleted list.
 *              However, please write full sentences for the side effects part if there are any.
 * Input(s): param0 - variable for...
 *           param1 - pointer to...
 * Return Value(s): number of failed attemps to...
 * Side Effects: (i.e. what variables are written to and what memory is modified)
 */
```
Use this at the beginning of all source files:
```
/*
 * Meaningful Title
 *
 * File Name:    xxx.c
 * Processor:    PIC18F46K80
 * Compiler:     Microchip C18
 * Version:      x.xx
 * Author:       First name Last Name
 * Created:      Academic year
 */
```
Use this at the beginning of all header files:
```
/*
 * Meaningful Title
 *
 * File Name:   xxx.h
 * Processor:   PIC18F46K80
 * Compiler:    Microchip C18
 * Author:      First name Last Name
 * Created:     Academic year
 */
```
Use the following section titles for organizing code outside the main function:
```
/*
 * PIC18F46K80 Configuration Bits
 */

/*
 * Global Variables
 */

/*
 * Interrupts
 */
```
Use the following section titles for organizing code inside the main function:
```
/*
 * Variable Declarations
 */

/*
 * Variable Initialization
 */

/*
 * Peripheral Initialization
 */
```
Use the following section titles for organizing code in the main file header:
```
/*
 * Code Control
 */

/*
 * Magic Numbers
 */

/*
 * Pin Definitions
 */

/*
 * Typedefs
 */
```