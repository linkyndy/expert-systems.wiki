# User Guide

The following represents a guide for using this expert system. After following all instructions, you'll end up with Prolog installed, with our expert system up and running and...with a programming language you should start to learn.

---

### Contents

* [Installation](#installation)
* [Starting the expert system](#starting-the-expert-system)
* [Using the expert system](#using-the-expert-system)

-----

### Installation

In order to run our expert system, you need to have Prolog installed on your local machine. To do this, if on a Mac and having Brew available, open a terminal and type the following:

```
brew install swi-prolog
```

Then, we need to copy the expert system to our machine. We'll clone it via git:

```
cd ~
git clone https://github.com/linkyndy/expert-systems.git
```

That's it! We you have our expert system installed, ready for action!

### Starting the expert system

Navigate to the directory where you've cloned the expert system. If you've followed the above step, type:

```
cd ~/expert-systems
```

In order to start the expert system, simply start Prolog in the console and load it with `main.pl`:

```
swipl -f main.pl
```

You will see that the Prolog console has been started. Head to the next section to play with around!

### Using the expert system

Once in the console, simply type:

```
main.
```

to start the expert system. Then, just follow the on-screen instructions. For example, here's the first question you will be asked:

```
?- main.
Which programming language should I learn first?
To answer, input the number shown next to each answer, followed by a dot (.)

Why do you want to learn programming?
0 For my kids
1 I don't know
2 Make money
3 Just for fun
4 I'm interested
5 Improve myself
|: 
```

To answer, simply type the number corresponding to the answer you want to select, followed by a dot (`.`). Say you would like to select `Just for fun`, type:

```
3.
```

Then you will be presented with another question. At the end, you will see which is the programming language you should start learning first:

```
C
Lingua franca of programming language
One of the oldest and most widely used language in the world
```

And that's it! Have fun with our expert system!