# Motivation
We're going to take our first steps at using a suite of new computer tools that will let you jump right into doing powerful data science. In this tutorial you can expect to learn how to:  
- Load a terminal emulator, navigate the command line, and execute several core `bash` programs 
- Open up an AWS EC2 instance to connect to a server online and execute code in the cloud  

# Workflow  

## Part 1 - Opening up the terminal emulator software
This one's easy! Just figure out the answer to the following question: Mac or PC?  
- If you have a **Windows machine** you should [already have installed the MobaXterm terminal emulator](https://github.com/devonorourke/PoreVita/wiki/Day-2#part-0---you-non-mac-enthusiasts) which will allow you to execute the same Unix-like commands as your Apple classmates. Search for the program in the bottom left of your screen and type `MobaXterm` until you see the software application listed. Click on it and we're ready to roll.  
- Do you have a Mac machine? Sweet. Do two things:  
  - Click on that *Spotlight* search icon in the top right of your computer and look for a program called `Terminal`. Open that up.  
- Do you have a **Linux machine**? Congrats, you're the weird kid!, but you already knew that...  

Everyone good? Now we can talk to the computer!  

## Part 2 - A note about text format with all these instructions  

You're going to see a couple of different ways that text is presented to you. This is intended to clarify when I'm trying to provide you instructions in sort of conversation-type fashion (as if I'm speaking to you) versus when I'm trying to give you the literal instruction of what to type into the computer terminal. When I'm attempting that conversational dialogue, text appears just like this. However, if there's specific code I want you to enter, I might type it out in a block like this:  
```
echo 'hello'
```

What this means is you should either copy and paste (or just type directly) those items in that _code block_ above. I might also specify something related to the computer syntax by putting a term in `code format` inline with our conversation. The idea here is that I could just as easily say that you should type `echo 'hello'` in the midde of this sentence, and you'd do the same thing as if it was in a _code block_. If there is something super short, I might put the code in line with our conversation, but for the most part I'll use code blocks to separate out everything in steps.   

## Part 3 - Let's use the console

What are we using the console for again (remember, **console** = Terminal for Mac users, MobaXterm for Windows people)? In principle, this software program is used to allow you, the user, to talk to the computer by typing commands you want the computer to execute. Imagine a world in which you don't have a mouse to click on things. How would you open your `Downloads` folder? How would you write an email? You'd need to come up with some sort of language to communicate what you want to do. That's exactly what we're going to learn about right now - asking yourself the question _"how do I perform task X"_ is essentially the same question as "_how do I tell a computer to do X_". We'll start by learning some of the most basic things you'll need to do over and over again.  


### Navigating the command line
You know how when you open a Finder/Explorer window on your computer to look for some file you search through folders within folders within folders? Like how you can have a folder called "My Documents", and within that maybe multiple folders for each class? And how within that class you have perhaps other folders for each unit? And within whatever that unit folder is called you have things like a Word document, pictures, maybe a spreadsheet file, or a movie? Computers simplify this whole thing by boiling down everything into two things: **directories** or **files**. Directories are places where you store things. Files are everything that isn't a directory, which is to say things hold data or programs that can execute functions.  

Why mention all this? Because when you're working within the console, you are essentially "in" one of those folders, and everything you do assumes that, by default, you are trying to do it in that very specific location. You can think of this "folders-in-folders-in-folders" structured as a tree - [see here for an example](http://dsl.org/cookbook/cookbook_8.html). With that tree structure in mind, let's get started moving around... 

First, let's figure out where we are right when we open up the `Terminal` program. Just type:
```
pwd
```
In case it wasn't obvious, you also need to press "return" or "enter" on your keyboard. Notice how the program then exeuctes the command and generates an output? Hopefully it looked something like this:  
```
/Users/devon
```
You'll probably have something slightly different, but a few key features to point out:  
1. Like any tree, we start at the root. Our directory structure - that is, the organization of how all the folders and files are related - starts with a single symbol `/`. This is the *root* directory. One folder *within* that directory - termed a *subdirectory* - is called `Users`. The next subdirectory (the folder within the `Users` folder) is termed `devon`. So what we really have are three levels of folders, going from the parent directory to subsequent subdirectories:  
**root** --> **Users** --> **devon**.  
Organizationally, the output of the `pwd` command showed something termed the **full path**, which is to say, an ordered list of directories (folders) from the most parent (root) directory to whatever your current directory is. In other words, `pwd` really just **P**rints the full path to the **W**orking  **D**irectory.

So `pwd` tells us where we are, but how do we get somewhere else? Because `Terminal` doesn't just show you all the contents of the current folder you are in, you might need to do something like **l**i**s**t them. Try typing:  
```
ls
```
Did you get a print out of several files and folders? By default you won't be able to discriminate which one is a directory and which one is a file (but you can with more information, I promise!). But let's say you knew that you wanted to navigate to the `Documents` folder. What we'd need to do would be to do something like **c**hange **d**irectories... How about:  
```
cd Documents
```
At first glance it doesn't look like anything happened, but did you notice how the command prompt changed? Before you would have seen something like:  
```
Devons-MacBook-Air:~ devon$
```
But now it is extended to:  
```
Devons-MacBook-Air:Documents devon
```
What's the difference? We moved into the `Documents` directory, and our command prompt indicates just that! You could always `ls` to check and see what the contents are in your current directory (assuming you know what's in the directory to begin with), but perhaps the simplest thing to do would be to use the `pwd` command to confirm that your Terminal program things you are where you are. Like so:  
```
pwd
/Users/do/Documents
```
This gives the impression that you can only move one level up at a time. Not quite - you can also move back one level with a shorthand command:  
```
cd ..
```
Notice how you're back to the parent directory of `Documents`? Just check with `pwd` and you'll notice that your full path should say something like `/Users/{your.name}`... note "your.name" is generic. Cool - so we can advance up or down one level with the `cd` function, but it turns out we can use the `cd` command to jump to whatever directory you want to, provided you enter the **full path** of the intended destination. 

**Warning - the next part is just an example - read through it until end of warning**  
Tiny example (you need not type this exactly); let's say I want to go to a folder that has the following path: `/Users/devon/Documents/Chemistry/Unit1`, and let's assume I started from `/Users/devon`. You might think the thing I'd need to do is:  

```
cd Documents
cd Chemistry
cd Unit1
```  

And, well, that would work, but that would be a tad wasteful if you knew where you were going. Instead, assuming you started in `/Users/devon`, you can get there in one step:  

```
cd Documents/Chemistry/Unit1
```

Interesting note - there's a sort of default "just get me home" command which will always take you back to whatever "home" your system has defined (by you if you want to): `cd`. In the default case that's `/Users/{your.name}`. So if you happened to be in a way, way out subdirectory (like `/Users/devon/Documents/Chemistry/Unit1`) you could navigate back the slow way:  

```
cd ..
cd ..
cd ..
```

Or more quickly, assuming you started from `/Users/devon/Documents/Chemistry/Unit1`, just type:  

```
cd
```

**End of warning - you've been warned - now time to start typing again**  

Great, so that's how you move about. With that in mind, navigate to your `Documents` directory. Now we're going to learn one more `bash` program for the time being (all these commands like `cd`, `pwd` and `ls` are programs): `mkdir`. Any guess what that means? **M**a**k**e **dir**ectory - that is, we're going to make a folder.  

Here's a thing to try: open up the Explorer/Finder icon on your screen with your mouse and click on the `Documents` folder to open it. Move the `Terminal` window and Finder windows into positions next to each other so you can see both at once.  Now move back to `Terminal` and assuming your at the `../Documents` directory, type:  

```
mkdir porevita2018
```  

Notice how a new folder named **porevita2018** magically appeared? Well not magic - you told the computer to create a directory named that in that place - so the computer is just doing what it's told. And that's the whole point!  Great, so in summary, you've learned how to:  
1. Load your terminal emulator with **Terminal** for Mac users, or **MobaXterm** for PC users.  
2. Determine where your command prompt is active in your file path (ie. what directory your in) with `pwd`.  
3. Change directories with `cd` and `cd ..`.  
4. List the contents of a directory with `ls`.  
5. Make new directories with `mkdir`.  

Awesome. Now that we can move around the command line of our personal computers, we're going to apply these skills to move around a virtual machine connected online - we're going to start doing some cloud computing with Amazon.  

## Part 4 - Amazon AWS  

