original authors:
@evanbowman
evanbowmanEvan Bowman
@mnktuk
mnktuk
@Mte90
Mte90Daniele Scasciafratte

<a href="https://scan.coverity.com/projects/evanbowman-blind-jump-portable">
  <img alt="Coverity Scan Build Status"
       src="https://scan.coverity.com/projects/21790/badge.svg"/>
</a>  

<p align="center">
  <img src="imgs_for_readme/heading.png"/>
</p>

<p align="center">
  <img src="imgs_for_readme/s7.png"/>
</p>

## Introduction

<p align="center">
  <img src="imgs_for_readme/s8.png"/>
</p>

Blind Jump is a simple action/adventure game, featuring procedurally generated level maps, collectible items, fluid animation, and meticulously designed color palettes. Evan Bowman started the project in late 2015 while in college, and resumed work on the code after a several year long hiatus, during which he was teaching himself oil painting. Originally developed for macOS, the game was rebuilt from scratch during the 2020 pandemic, with a new custom engine. Blind Jump now compiles for various other platforms, including Linux, Windows, Nintendo Gameboy Advance, and Sony PlayStation Portable. This repo is a BASIC language port targeting SmileBasic4 on the Nintendo Switch.

<p align="center">
  <img src="imgs_for_readme/s1.png"/>
</p>

<p align="center">
  <img src="imgs_for_readme/s2.png"/>
</p>

<p align="center">
  <img src="imgs_for_readme/s5.png"/>
</p>

<p align="center">
  <img src="imgs_for_readme/s3.png"/>
</p>

<p align="center">
  <img src="imgs_for_readme/s4.png"/>
</p>

## Gameplay

### Controls

Use the directional buttons or the analog stick to move, the B button to shoot, and the A button to interact with things and to select items and options in the game's menus. If you hold the B button while walking, you will shoot repeatedly, and also the player will strafe. Tap A while walking to dodge.

Hold the right shoulder button, or the left shoulder button, to open up a quick item selector menu, or a minimap, respectively.

Some people prefer to have the strafe and shoot mapped to different keys. For an alternate button mapping, where A=strafe, B=shoot, and Left_Bumper=dodge, switch the strafe key setting to separate in the settings menu.

<img src="imgs_for_readme/item_quick_select.gif"/>
<img src="imgs_for_readme/quick_map.gif"/>

To access all for your items, press select. Press start for more options.

### Multiplayer

<img src="imgs_for_readme/multiplayer_connect.gif"/>

Switch multiplayer in SmileBasic4 will likely be limited to Split-Screen as there is no networking within SmileBasic4 apps without using an exploit.

### Secrets

#### Boss Rush Mode

With the title screen open, press select fifteen times, and the game will enter a boss-rush mode. Note that entering boss-rush mode is equivalent to starting a new game, and you will lose any items that you may have collected.

Technically, you may also enter boss-rush mode at any time, by opening the script console (see below), and executing the command: `(set 'debug-mode 7)`. The next transporter will then take the player to a boss.

#### Script Console

Open the pause screen, and press the left bumper repeatedly, and a menu option for a script console will appear in the pause menu. The console gives you access to the game's lisp interpreter, allowing you to manipulate certain variables, add items, jump to levels, etc. See [LISP](#lisp) for more info about the lisp dialect. Press A to enter text, and B for backspace (B will also exit the console if the text entry is empty). Press start to enter a command, and press L to open a list of variable autocomplete options. If the completion list is open, you may press A to select a completion, or B to cancel out of the autocomplete. The intrepreter will highlight excessive closing parentheses in red, making it easier to keep track of parens for really long lines where you cannot see the beginning of the command.

<img src="imgs_for_readme/console.gif"/>

## Implementation

This repository contains a substantial re-write of the original BlindJump code. In the current iteration, the core parts of the code have no external dependencies, and target a [theoretically] platform-neutral hardware abstraction layer. The forked-from version of BlindJump runs on Gameboy Advance, PSP, and has partial support for Desktop OSs via SFML. When porting the game to a new platform, one only needs to re-implement the Platform class in source/platform/.

The game is written almost entirely in C++, along with a small amount of C, a custom dialect of LISP, as well as a teeny bit of ARM assembly.

This is a BASIC language port of Blind Jump for SmileBasic4 on Nintendo Switch.

## Building

SmileBasic4 on Nintendo Switch doesn't require pre-compiling the source code, it runs and compiles BASIC language code in real-time. Just run the game project.

## Contributing
~from the forked-repo~
The best way to help this project along, would be to download and play the game. All suggestions for improvements are welcome.

### Music

The original music has been preserved and is credit to the Authors as the original Blind Jump forked-from repo.

## Localization

Multi-language support should still be in tact.

## Security

This is a vibe coded ai port of Blind Jump portable to Nintendo Switch's SmileBasic4.

## Downloads

If allowed I will upload to the SmileBasic4 server's with EvanBowman and all credited, then share the public download key code, so anyone can get it with a simple ascii string and wifi on their switch, provided they have SmileBasic4.

## Feedback

Have an opinion about the game, or suggestions for improvements? I encourage you to create an issue, or to leave a comment over [here](https://evanbowman.itch.io/blindjump).

## Licence

Most of the code in this project is available under the MIT licence. The Gameboy Advance and PlayStation Portable builds of the project reference code from external/libgba and glib2d (respectively), which are GPL projects. Consequently, the Gameboy Advance and PSP builds must be distributed under the terms of the GPL licence. The game is already open source, so this makes little difference, just worth mentioning, for people reading the code. As the Desktop builds of the project do not reference the gpl'd code in any way, the desktop builds are not GPL.

All of images and character designs belong to Evan Bowman, and should not be used for commercial purposes without permission. The music belongs to various composers. Most of the music tracks are Creative Commons and merely require attribution (see the game's ending credits), but a few of the music tracks may not allow distribution in a commercial context. These tracks would need to be replaced, if copies of the game were to be sold.

## LISP

(Blind Jump Symbolic Expression Evaluator)

Blind Jump uses a custom LISP dialect for lightweight scripting. In the settings menu, the game allows you to launch a repl while the game is running, to manipulate game state (for gameboy builds, the game will render an onscreen keyboard and console, for desktop builds, the game will pause, and read from the command line). See below for a brief overview of the language. If you've used Scheme, many things will feel familiar.

* LISP-1
* Supports Tail Call Optimization (for compiled bytecode)
* Lexically scoped
* Includes a bytecode compiler, with a small set of optimization passes

If you just want to try out the interpreter, see [here](http://evanbowman.github.io/portfolio-index.html#lisp).

### Language

#### S-Expressions
Like All LISP languages, our interpreter represents code using a notation called S-Expressions. Each S-Expression consists of a list of space-separated tokens, enclosed with parentheses. For example:
```LISP
(dog cat bird) ;; This is an S-Expression

(1 2 cat 5 pigeon) ;; This is also an S-Expression

() ;; So is this.
```
When you enter an S-Expression, the first element in the list will be interpreted as a function, and the remaining elements will be supplied to the function as arguments.
```LISP
(+ 1 2 3) ;; Result: 6
```
In some scenarios, you do not want an S-Expression to be evaluated as a function. For example, you may simply want a list of data. To prevent evaluation of an S-Expression, prefix the expression with a `'` character.
```LISP
;; NOTE: without the quote character, the interpreter would have tried to call a function called dog,
;; with the arguments cat and 3.
'(dog cat 3) ;; Result: '(dog cat 3).
```

#### Variables

To declare a variable, use the `set` function, along with a variable name symbol, followed by a value:
```LISP
(set 'i 5)
```
Now, variable `i` stores the value `5`, so `5` will be substituted wherever you type the variable `i`:

```LISP
(+ i i) ; -> 10
```


#### Data types

##### Nil
The simplest data type in our language. Represents nothing. Represented by the `nil` keyword, or by the empty list `'()`.

##### Integer
A 32 bit signed integer. For example; `0`, `1`, or `2`. Due to the way that our interpreter tokenizes variable names, there is currently no way to specify negative numbers, although you can work around the issue by subtracting from zero, e.g.: `(- 0 5)` for -5.

##### Cons Pair
Arguably the most important data type in our language. Implements a pair of two values. To create a pair, invoke the `cons` function, with two arguments:
```LISP
(cons 1 2) ;; -> '(1 . 2)
```
LISP interpreters represent lists as chains of cons pairs, terminated by nil. For example:
```LISP
(cons 1 (cons 2 (cons 3 nil))) ;; -> '(1 2 3)
```
Or more simply, you could just use the `list` function:
```LISP
(list 1 2 3) ;; -> '(1 2 3)
```

##### Functions (lambdas)
A function, or lambda, contains re-usable code, to be executed later. To declare a lambda, use the `lambda` keyword:
```LISP
(lambda
  (cons 1 2))
```
You may want to store the lambda in a variable, so that you can use it later:
```LISP
(set 'my-function 
  (lambda
    (cons 1 2)))
```
Now, when you invoke my-function, the code you wrote within the lambda expression will be evaluated:
```LISP
(my-function) ;; -> '(1 . 2)
```
But for a function to be really useful, you'll want to be able to pass parameters to it. Within a function, you may refer to function arguments with the $ character, followed by the argument number, starting from zero. For example:
```LISP
(set 'temp
  (lambda
    (cons $0 $1)))
    
(temp 5 6) ;; -> '(5 . 6)
```
You may also refer to an argument with the `arg` function, e.g. `(arg 0)` or `(arg 5)`. To ask the interpreter how many arguments the user passed to the current function, you may use the `argc` function.

Note: The gba has limited memory for interned symbol strings, so I chose to support numbered function arguments by default. If, instead, you want functions with named arguments, see [macros](#macros).


To refer to the current function, invoke the `this` function.
```LISP
((lambda) ((this))) ;; Endless loop, because the function repeatedly invokes itself.
```
(above snippet): In mathematical theory, we call a function defined in terms of itself a recursive function. After cons pairs, you might call recursion the second most import concept in understanding LISP.

##### Strings

A sequence of characters. Declare a string with by enclosing characters in quotes "".

##### Symbols

Declare a symbol by prefixing a word with the quote character, `'abc`. 

### Macros

Blind Jump's lisp interpreter, like most lisp dialects, features powerful macros, allowing users to transform the language in profound ways.
Practically any of the unusual choices that I made for this lisp dialect may be painted over with macros. For example, maybe you do not like the numbered argument syntax. The interpreter includes the `fn` macro below, which adds functions with named arguments to the language. Like common-lisp, we use quasiquote along with unquote and unquote splicing to implement macros.

```lisp
(macro fn (args body)
 (if (not args)
     `(lambda ,@body)
   `(lambda
     (let ,((lambda
             (if (not $0)
                 $1
               ((this)
                (cdr $0)
                (cons (list (car $0) (symbol (string "$" $2))) $1)
                (+ $2 1))))
            args nil 0)
       ,@body))))
       
;; An old-style function that accepts two parameters:
(lambda
  (+ $0 $1))
  
;; Using the fn macro:
(fn (a b)
  (+ a b))
```
Some of the language's syntax, in fact, is implemented with macros. For example, the short-circuit or expression:
```lisp
(macro or (expr)
 `(if ,(car expr)
      1
    ,(if (cdr expr)
         (cons 'or (cdr expr))
       0)))
```
Important: This lisp environment expands all macros while reading expressions. `read` will perform macro expansion. Partly due to performance concerns on the gba, so that we do not need to parse expressions twice and reallocate duplicate copies of lisp code, as our lists are immutable. The reader expands macros immediately after reading each nested list from the input stream. As a consequence, macros that instantiate other macros _must be declared before the macros that they depend on_, otherwise, the reader will eagerly expand macros while parsing the definitions of other macros. As demonstrated above, macros can safely instantiate themselves recursively, one just needs to be careful about the order in which macros are declared (if the body of macro A references macro B, A should usually be declared before B).


### Library

Blind Jump LISP provides two sets of functions:
* Builtin library functions
* Builtin engine API functions

The builtin library functions implement useful generic algorithms, while the engine API functions provide methods for altering game state. Often, you'll find yourself using the builtin library functions in conjunction with the engine API functions. First, we'll cover the builtin library functions.

#### set
`(set <symbol> <value>)`
Set a global variable described by `<symbol>` to `<value>`. 
For example:
```LISP
(set 'a 10) ;; a now holds 10.
```
You may be wondering why `set` accepts a symbol as an argument. I did not implement `set` as a macro or a special form, but instead, as a regular function. The whole dialect only has three special forms, `lambda`, `if`, and `let`. I implemented everything else as a builtin function, so unlike other lisp dialects, you need to specify a quoted symbol when assigning a variable.

#### cons
`(cons <first> <second>)`
Construct a pair, from parameters `<first>` and `<second>`.
```LISP
(cons 1 'fish) ;; -> '(1 . fish)
```
#### car
`(car <pair>)`
Retrieve the first element in a cons pair.
```LISP
(car '(1 . fish)) ;; -> 1
```
#### cdr
`(cdr <pair>)`
Retrieve the second element in a cons pair.
```LISP
(cdr '(1 . fish)) ;; -> 'fish
```

#### list
`(list ...)`
Construct a list containing all parameters passed to the list function.
```LISP
(list 1 2 3 4) ;; -> '(1 2 3 4)
```

#### arg
`(arg <integer>)`
Retrieve an arument passed to the current function.

#### progn
`(progn ...)`
Return the value of the last parameter passed to progn.

#### not
`(not <value>)`
Return `1` if `<value>` is `0` or `nil`. Return `0` otherwise.

#### equal
`(equal <value> <value)`
Return `1` if both parameters are equivalent. Return `0` otherwise.

#### +
`(+ ...)`
Add all integers passed to `+`.

#### apply
`(apply <function> <list>)`
Invoke `<function>`, passing each argument in `<list>` as a parameter to `<function>`.
```LISP
(apply + '(1 2 3 4 5)) ;; -> 15
(apply cons '(1 2)) ;; '(1 . 2)
```

#### fill
`(fill <integer> <value>)`
Create a list with `<integer>` repetitions of `<value>`.
```LISP
(fill 6 5) ;; -> '(5 5 5 5 5 5)
(fill 4 'cat) ;; -> '(cat cat cat cat)
```

#### gen
`(gen <integer> <function>)`
Generate a list of `<integer>` numbers, by invoking `<function>` on each number from `0` to `<integer>`.
```LISP
(gen 5 (lambda (* 2 $0)) ;; -> '(0 2 4 6 8)
```

####  length
`(length <list>)`
Returns the length of a list.
```LISP
(length (list 0 0)) ;; -> 2
```

#### <
`(< <integer_1> <integer_2>)`
Return `1` if `<integer_1>` < `<integer_2>`. Return `0` otherwise.

#### >
See `<`

#### -
`(- <integer> <integer>)`
Subtract two integers.

#### * 
`(* ...)`
Multiply all integer arguments together.

#### /
`(/ <integer> <integer>)`
Divide two integers.

#### interp-stat
`(interp-stat)`
Return a lisp representing the LISP interpreter's internal state variables.

#### range
`(range <integer:begin> <integer:end> <integer:incr>)`
Generate a list of integers from begin to end, incrementing by incr.

#### unbind
`(unbind <symbol>)`
Delete a global varaible. Be careful!

#### symbol
`(symbol <string>)`
Create a symbol from a string.

#### string
`(string ...)`
Create a string by converting all arguments to strings and concatenating them.

#### bound
`(bound <symbol>)`
Return `1` if a variable exists for a symbol, `0` otherwise.

#### filter
`(filter <function> <list>)`
Return the subset of `<list>` where `<function>` returns 1 when invoked with elements of `<list>`.
```LISP
(filter (lambda (< $0 5)) '(1 2 3 4 5 6 7 8)) ;; '(1 2 3 4)
```

#### map
`(map <function> <list>)`
Return a list representing the result of calling `<function>` for each element of `<list>`.
```LISP
(map (lambda (+ $0 3)) (range 0 10)) ;; '(3 4 5 6 7 8 9 10 11 12)
```
NOTE: You may pass multiple lists to map, and multiple elements, one from each list, will be passed to `<function>`
```LISP
(map (lambda (+ $0 $1)) (range 0 10) (range 10 20)) ;; '(10 12 14 16 18 20 22 24 26 28)
```

#### reverse
`(reverse <list>)`
Reverse a list.

#### gc
`(gc)`
Manually run the garbage collector. If you do not know what garbage collection is, do not worry about this function, as it runs automatically anyway.

#### get
`(get <list> <integer>)`
Retrieve element from `<list>` at index `<integer>`.

#### eval
`(eval <list>)`
Evaluate data as code.
```LISP
(eval '(+ 1 2 3)) ;; 6

(eval (list '+ 1 2 3)) ;; 6
```

#### this
`(this)`
Return the currently executing function. Only makes sense to call `this` within a lambda.

#### compile
`(compile <lambda>)`
Compiles a lisp function to bytecode, and returns the new function. Bytecode functions run faster and take up less space than lisp functions.

#### disassemble
`(disassemble <lambda>)`
Disassemble a bytecode function, allowing you to inspect the bytecode. By default, writes the output to UART, you you will not see anything if you run this function in the on-screen script console.

### API

#### make-enemy
`(make-enemy <integer:enemy-type> <integer:x> <integer:y>)`
Create enemy at x, y. See enemy- variables in the autocomplete window for available options.

#### level
`(level <integer>)`
When invoked with an integer parameter, sets the current level number. When invoked with no parameters, returns the current level number.

#### add-items
`(add-items ...)`
Adds each parameter to the inventory.
```LISP
(add-items item-accelerator item-lethargy)

(apply add-items (range 0 30)) ;; add item ids from range 0 to 30 to the inventory.
```

#### get-hp
`(get-hp <entity>)`
Return health for an entity. (NOTE: call `(enemies)` to list enemy ids, or specify `player`).

#### set-hp
`(set-hp <entity> <integer>)`
Set entity's health to `<integer>`.

#### kill
`(kill <entity>)`
Set an entity's health to zero.

#### get-pos
`(get-pos <entity>)`
Return a pair of `'(x . y)`, representing an entity's position.

#### set-pos
`(set-pos <entity> <integer> <integer>)`
Set an entity's position.

#### add-score
`(add-score <integer>)`
Add score. Returns the new score. `(add-score 0)` to get the current score.

#### toggle-stats
`(toggle-stats)`
Toggle the engine status hud. Displays an estimated framerate and other stuff.

#### enemies
`(enemies)`
Return a list of all enemies in the game.
```LISP
;; For example
(map kill (enemies)) ;; kill all enemies
(map get-pos (enemies)) ;; get positions for all enemies
```

### Example
Here's a concise little implemenation of merge sort, using the language features described above.
```lisp
(set 'bisect-impl
     (compile
      (lambda
        (if (not $1)
            (cons (reverse $2) $0)
          (if (not (cdr $1))
              (cons (reverse $2) $0)
            ((this)
             (cdr $0)
             (cdr (cdr $1))
             (cons (car $0) $2)))))))

(set 'bisect (lambda (bisect-impl $0 $0 '())))

(set 'merge
     (compile
      (lambda
        (if (not $0)
            $1
          (if (not $1)
              $0
            (if (< (car $0) (car $1))
                (cons (car $0) ((this) (cdr $0) $1))
              (cons (car $1) ((this) $0 (cdr $1)))))))))


(set 'sort
     (lambda
       (if (not (cdr $0))
           $0
         (let ((temp (bisect $0)))
           (merge (sort (car temp))
                  (sort (cdr temp)))))))
```
Another example, to demonstrate the flexibility of our expression evaluator. Here, we define cons, car, and cdr as higher-order functions:
```lisp
(set 'mcons
     (lambda
       (let ((car $0) (cdr $1))
         ($0 car cdr))))

(set 'mcar (lambda ($0 (lambda $0))))

(set 'mcdr (lambda ($0 (lambda $1))))

(mcar (mcons 1 2)) ;; -> 1

```
[Contents↑](#contents)
