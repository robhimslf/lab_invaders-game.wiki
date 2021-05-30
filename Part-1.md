# Part 1

This is part 1 of a series of posts to create a web-based version of the old [_Space Invaders_](https://en.wikipedia.org/wiki/Space_Invaders) game.

**Other parts in the series:**

- Part 1 (*you are here*)
- [Part 2](Part-2)
- [Part 3](Part-3)
- [Part 4](Part-4)
- [Part 5](Part-5)

***

## What We'll Do in Part 1
- [Step 1: Create Your Project in VSCode](#step-1-create-your-project-in-vscode)
- [Step 2: Generate the `package.json` Manifest](#step-2-generate-the-packagejson-manifest)
- [Step 3: Install Phaser with Node Package Manager](#step-3-install-phaser-with-node-package-manager)
- [Step 4: Set Up a Web Server](#step-4-set-up-a-web-server)
  - [Task: Install Live Server](#task-install-live-server)
  - [Task: Use Live Server](#task-use-live-server)
- [Step 5: Create `index.html`](#step-5-create-indexhtml)
- [Step 6: Create `invaders.js`](#step-6-create-invadersjs)
- [Step 7: Run the Project](#step-7-run-the-project)

## Step 1: Create Your Project in VSCode

You should be greeted with a screen much like the one below. Go ahead and click the **Open folder...** option beneath the word "Start".

![Open folder...](images/part-1/vscode-1.jpg "Click \"Open folder...\"")

***

After clicking it, you'll be given a Windows dialog to add a folder to your workspace. Use the left-hand panel of this screen -- you'll see things in there like "This PC", "Documents", etc. -- to navigate to a spot to plant your project folder.

*It's important that you keep your files organized. I have the benefit of an additional hard drive solely to keep all of my projects separate, but you don't have to do that. Just pick one folder where you'll store all of your projects. If you need an idea, click "Documents," and then click "New Folder". Name your new folder "Projects". Then keep reading.*

As you can see from this next screenshot, I've chosen to place my project folder in `D:\Lab\invaders`. Make sure you double-click your new folder *before* you click **Select Folder**.

!["Open Folder" dialog](images/part-1/vscode-2.jpg "\"New folder\", name that bad boy, double-click it, and \"Select Folder\".")

***

After you click **Select Folder**, VSCode will look like this. Note that my new folder name is in that left-hand panel.

![VSCode workspace](images/part-1/vscode-3.jpg "Best folder name ever.")

## Step 2: Generate the `package.json` Manifest

Inside VSCode -- near the very tip-top just beneath the title bar -- click **View** in the main menu. In the dropdown menu that appears, click **Integrated Terminal**.

![View > Integrated Terminal](images/part-1/nodejs-from-menu.jpg "Opening the \"Integrated Terminal\" in VSCode.")

***

After clicking, VSCode opens a new area near the bottom. This is called the "Integrated Terminal", and it looks like this.

![Integrated Terminal](images/part-1/nodejs-console.jpg "We're going to type some stuff in here!")

***

To generate a new `package.json` file, we need to type something in that area.

```sh
npm init
```

Just like this.

!["npm init"](images/part-1/nodejs-npm-init.jpg "\"npm init\" will generate our package.json file.")

***

After you type that, press Enter. It'll think for a second, and then update with this text.

```sh
This utility will walk you through creating a package.json file.
It only covers the most common items, and tries to guess sensible defaults.

See `npm help json` for definitive documentation on these fields
and exactly what they do.

Use `npm install <pkg>` afterwards to install a package and
save it as a dependency in the package.json file.

Press ^C at any time to quit.
package name: (invaders)
```

It wants us to give it a name for our project. It says "package," but that's an interchangeable word in NodeJS. Notice that right after `package name:` it says `(invaders)`? NPM is *suggesting* a value for you to use. You can give it a different name, or you can just press Enter and it'll use what's inside the parentheses.

Now we see:

```sh
version: (1.0.0)
```

Again, same deal. You can just press Enter to use the suggested value in the parentheses. In fact, you can do that for all of these steps.

Eventually, it'll spit out some extra lines, and ask:

```sh
Is this OK? (yes)
```

!["Is this OK?"](images/part-1/nodejs-npm-init-output.jpg "After clicking Enter seven times.")

***

Press Enter!

Poof! We have our freshly generated `package.json` file!

![New package.json file](images/part-1/nodejs-new-packagejson.jpg "Voila! A new package.json file, ready to go!")

## Step 3: Install Phaser with Node Package Manager

"Wait, wait. What the heck is Phaser?"

[Phaser](https://phaser.io/) is a free and open-source game engine built using JavaScript, and intended for use in a web browser. It handles some of the heavy lifting that is usually required to make graphical games, so we don't have to. There are [many](http://www.melonjs.org/) [other](http://www.kiwijs.org/) [game](http://craftyjs.com/) [engines](http://www.pixijs.com/) out there, and this is by no means an exhaustive list. I'm choosing Phaser because it's pretty simple to use, and fairly easy to understand right out of the box.

In order to *use* Phaser, we have to include it in our project. We could just go to Phaser's website, and directly download the file that we need.

But I'd rather introduce you to the joys of something we call *dependency management*.

It's a lot like making a sandwich. You can't make a sandwich without bread or peanut butter. The sandwich *needs* those ingredients, or it wouldn't be a sandwich. One could say that in order to be a sandwich, it *depends* on those ingredients. Our game is going to *depend* on Phaser, which makes it a *dependency*.

Libraries like Phaser can update quite often, which means that if we want to make sure we're using the best stuff, we have to constantly go out, look for an update, redownload it, and put it back into our project.

That gets tedious.

To get Phaser into your project, we have two steps to accomplish. We have to generate a manifest file called `package.json` inside our project folder, and then we have to add Phaser *to* that manifest.

You can think of a manifest file as a sort of sandwich recipe in that it keeps track of our ingredients (dependencies), how much of each we need (the version of the package), and from which store we should get it (the origin of the package; we'll always pull from the official NPM repository, so this won't ever change).

Since we already created the `package.json` file in the previous step, all we need to do now is add Phaser *to* that file.

We need to go back to our VSCode console area.

Type this:

```sh
npm install phaser@3.9.0 --save
```

We're instructing `npm` to `install` the `phaser` library -- specifically `3.9.0` -- and to `--save` it to our `package.json` manifest.

![npm install phaser](images/part-1/nodejs-npm-install-phaser.jpg "Using npm to install the phaser 3.9.0 library.")

***

Press Enter, and you'll see some behind-the-scenes text as NPM finds the Phaser library, and shows you the output. It's telling us what it's doing as it does it; nothing sneaky. It also very helpfully checks the packages for weaknesses or bad things. You can see that in the line that says `audited 2 packages in 2.87s found 0 vulnerabilities`. Pretty cool.

![npm install phaser complete](images/part-1/nodejs-npm-phaser-installed.jpg "Phaser downloaded, and saved in package.json.")

***

You might have noticed a couple of lines that said `WARN`, and they point out that there's `No description` and `No repository field`. These are things that NPM *likes* to see in the `package.json` file that we generated, but they're *not* required. You can safely ignore those warnings.

## Step 4: Set Up a Web Server

Our web browsers won't allow us to run just any code on our local workstations. This is part of a greater effort by the browsers to protect us from malicious attempts to gain access to our file system. All of your favorite websites are hosted on one or more *web servers*, and there's a special language that browsers and web servers use to talk to each other. When we want to open files on our own computers - without a web server - there's only a tiny bit that the browser understands.

So we need a web server, and thankfully there's an easy way to get one quickly without a lot of headache.

### Task: Install Live Server

Back to the VSCode console area! This time type:

```sh
npm install live-server -g
```

Hmm. Looks a little different from the Phaser install, right? `npm install` looks normal, but we didn't specify a version this time (`@<number>`). And there's no `--save`! And what's with that `-g`?!

When you don't provide a version, NPM assumes that you just want the latest version of that package. I provided one for Phaser because I want to specifically use a version that's still being created; a "future" version that Phaser makes available, so we developers can get used to the new stuff that it provides over the "current" version. Not all packages have this. If we'd installed Phaser without the `@3.9.0`, then we'd have gotten a version of Phaser where the code that we're going to write doesn't work. For the Live Server package, we don't care about that since we're not going to write code that uses it.

And speaking of that, the `-g` in that line means to "install it globally" and *not* as a dependency of this project. Why would we do that? Because Live Server is just a piece of helper code, and our project doesn't *need* it to run. You can think of it as the plate that you put your finished sandwich on. We don't *need* a plate to pick up and transport our sandwich, but it makes it easier.

And when you install a package globally, you can then use it in any project on your computer without having to install it again!

Go ahead and press Enter to run the Live Server install.

![npm global install live-server](images/part-1/nodejs-npm-liveserver.jpg "Globally installing live-server with npm.")

### Task: Use Live Server

With the Live Server package installed, let's take a look at our `package.json` file. Go ahead and click the file in the left panel of the screen just beneath your project name.

![VSCode package.json view](images/part-1/vscode-packagejson-view.jpg "What our package.json file should look like.")

***

There's a block of code in there that looks like this inside the `scripts` block. See it?

```javascript
"test": "echo \"Error: no test specified\" && exit 1"
```

Let's change that line to look like this:

```javascript
"start": "live-server --port=3000"
```

![package.json start script](images/part-1/packagejson-liveserver.jpg "Thankfully, \"red arrow\" is not a key on your keyboard.")

***

Go ahead and save `package.json`. You can do this by clicking **File > Save** in the main menu at the top, or by pressing **Ctrl+S** on your keyboard.

## Step 5: Create `index.html`

Most of our game code is going to be in a JavaScript file, but the web browser needs an HTML file to get things started. Let's create a simple one just to get us moving.

Move your mouse to hover over that horizontal bar that has our project name in it. When you do, you'll get some new icon buttons. The left-most icon button is the "New File" button. Click it.

![VSCode new file](images/part-1/newfile-indexhtml.jpg "Creating a new file in VSCode.")

***

Name your new file `index.html`. This is important. Web servers look for certain default starting pages, so if you name it something like `invaders.html`, your web server might have a problem.

![index.html file name](images/part-1/indexhtml-named.jpg "This must be named index.html, or shenanigans.")

***

Press Enter, and VSCode will show us our new empty file on the right side of the screen.

Let's make some magic.

I want you to type out the following in your `index.html` file:

```html
<!doctype html>
<html>
    
    <head>
        <title>Invaders!</title>
    </head>

    <body>
        <div id="invaders"></div>

        <script src="node_modules/phaser/dist/phaser.min.js"></script>
        <script src="invaders.js"></script>
    </body>

</html>
```

Since this HTML is such a minor part of this project, I'm going to save the primer on HTML for a later post. There are only three lines that we should look at right this second.

The first is:
```html
<div id="invaders"></div>
```

You can think of this as the cup in which we're going to pour the JavaScript that is our game. It gives Phaser a piece of the screen to use for *rendering* -- a fancy term for how things are drawn on a computer screen.

The second line we should look at is:
```html
<script src="node_modules/phaser/dist/phaser.min.js"></script>
```

This is the whole Phaser engine in a single file, and of the two `script`s that we're using, it *must come first*.

The last line to take note of is:
```html
<script src="invaders.js"></script>
```

This is the file that we're going to create next, and it's going to hold our actual game code! Let's do that now.

## Step 6: Create `invaders.js`

The process is just the same as when we created `index.html`. We'll hover over the bar on the left where our project name is, and click the left-most icon button to create a new file.

This time we're going to name our new file "invaders.js".

Like so:

![create invaders.js](images/part-1/invadersjs-create.jpg "Creating the invaders.js file.")

Once again, an empty file. That's okay, we'll fill it with good stuff soon.

## Step 7: Run the Project

Yep, we have enough to actually see something happen in the browser now. I want to show you something cool.

If you closed your VSCode console area, open it back up by clicking **View > Integrated Terminal** from the main menu at the top of the screen.

Remember that line of code I had you change in `package.json`? We did that for a reason.

In your VSCode console area, type this:

```sh
npm start
```

Press Enter.

![npm start](images/part-1/nodejs-npm-start.jpg "\"npm start\" is going to do something magical!")

***

Your browser opened! It has your -- very blank -- project already loaded up! Cool!

![npm start running](images/part-1/npm-start-running.jpg "Tada! A live web server ready to go!")

***

**BUT THAT'S NOT ALL!**

In VSCode, let's edit `index.html`. Don't close your browser.

Change this line:
```html
<title>Invaders!</title>
```

to this:

```html
<title>I'm Awesome!</title>
```

and save!

Look at your browser window. The title updated *instantly* without you having to do anything except edit the file, and save it.

![I'm Awesome!](images/part-1/im-awesome.jpg "ShamWOW!")

***

This is going to be *extremely* handy as we edit our game, and want to see the changes instantly.

And this is where part 1 ends. The next part to this is going to be fairly involved, so we'll dive right in for part 2! Slowly but surely, we're getting to the good stuff!