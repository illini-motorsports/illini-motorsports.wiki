[This](https://github.com/outsideris/popularconvention) is a good place to start. It doesn't have anything specific to `c++` or `c`, but it can give you a good idea of the right way to go. If you're really bored, you can read [this](http://users.ece.cmu.edu/~eno/coding/CCodingStandard.html) as well.

# Commit Messages
Commit messages should be useful and descriptive so that someone else on the team knows what was done in the commit. Limit the first line to 72 characters. If you still have more information after that, end your sentence, hit enter twice, and start writing the rest of the message. Generally, commit messages should be written in the imperative. For example `Fix terrible bug.` or `Add awesome feature.`, instead of `Adding new thing` or `I fixed something.`. End your commit messages with a period. If the commit is a work-in-progress, add `WIP.` before your message. I know nobody wants to take the time to do this properly, but it will really make life easier for the whole team in the end.

[Example](https://github.com/flytenow/icarus/commit/6091d42e9136d3b50e20f5582f72c204d1a88bea)

# Whitespace and Encoding
It is important to clean the files clean and orderly. In order to do this, we will follow a set of conventions:

## Tabs

### Spaces for Tabs
Tab characters are bad, because they show up as different widths in different editors and viewers. Almost all editors (including MPLAB) have settings to insert tabs with spaces. The following command will convert all tabs to spaces in files tracked by git:

```
$ cd some-git-repo
git ls-files | xargs -n 1 bash -c 'expand -t 4 "$0" > /tmp/e && mv /tmp/e "$0"'
```

### Tab width
Always use `2` spaces as a tab. This keeps lines short and tidy.

## Line endings
Due to some really stupid design choices, windows uses `CR LF` (carriage return line feed) as the newline characters. Unix, and everything else, uses `LF` only. We always want our files to use unix line endings. The following shell command can be used to convert all files in your current git repo from windows line endings to unix line endings:

```
$ cd some-git-repo
$ git ls-files | xargs -n 1 dos2unix
```

## Trailing whitespace
Trailing whitespace is just the worst. Keeping trailing whitespace out of the git history is necessary. You can use the pre-commit git hook to prevent you from commiting trailing whitespace. To enable:

```
$ cd some-git-repo
$ mv .git/hooks/pre-commit.sample .git/hooks/pre-commit
```

# Coding Conventions
Overall use your best judgment and be consistent with your code. Usually what is taught in classes like ECE190 and ECE391 apply here as well. There's just a few things that must be consistent across the projects for future readability. That's the entire point of this. Future generations will reference this code and it's important to be well organized because it's very easy for information to be lost when there's a brand new team every four years.

All functions in the source files must be preceded by this header:
```
/**
 * This is the description of the function. Please make this full sentences with correct punctuation.
 * The explanations for the "Input(s)" and "Return Value(s)" can be treated like a bulleted list. However, 
 * please write full sentences for the side effects part if there are any.
 *
 * Input(s): param0 - variable for...
 *           param1 - pointer to...
 * Return Value(s): number of failed attemps to...
 * Side Effects: (i.e. what variables are written to and what memory is modified)
 */
```
Use this at the beginning of all source files:
```
/**
 * ProjectName
 *
 * Processor:    PIC18F46K80
 * Compiler:     Microchip C18
 * Author:       Firstname LastName
 * Created:      Academic year
 */
```
Use this at the beginning of all header files:
```
/**
 * ProjectName Header
 *
 * Processor:   PIC18F46K80
 * Compiler:    Microchip C18
 * Author:      Firstname LastName
 * Created:     Academic year
 */
```
Use the following section titles for organizing code outside the main function:
```
/**
 * PIC18F46K80 configuration bits
 */

/**
 * Global variables
 */

/**
 * Interrupts
 */
```
Use the following section titles for organizing code inside the main function:
```
/**
 * Variable declarations
 */

/**
 * Variable initialization
 */

/**
 * Peripheral initialization
 */
```
Use the following section titles for organizing code in the main file header:
```
/**
 * Code control
 */

/**
 * Magic numbers
 */

/**
 * Pin definitions
 */

/**
 * Typedefs
 */

/**
 * Function definitions
 */
```