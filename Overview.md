## What is Nix
Nix is a language that was created by Eelco Dolstra in 2003, nix is a functional programming language which means that there are no statements in nix, everything is an expression and a function and everything must return a value

Nix's primary goal was to solve dependency-hell and create a simple, robust method of creating a reproducible environment for any piece of software, written in any language, on any machine, anywhere in the world

Nix itself is a language that can take care of files, libraries, build systems and handle different types of automation to have one, single, clean method to take care of all tedium in a project so that you, the programmer, can just do you work

With that in mind, once you learn the language and understand the system and its nuances, you can get extremely close to that stated goal

If you want to learn all the details of nix and how it functions and why it was created i would highly recommend reading the [PHD thesis](https://edolstra.github.io/pubs/phd-thesis.pdf) explaining everything

But of course that is pretty long and can get boring, so for those of you who dont really care that much and just want the gist of it, heres a bunch of youtube videos
- [Nix in 100 Seconds](https://www.youtube.com/watch?v=FJVFXsNzYZQ&pp=ygUWbml4IGZyb20gdGhlIGdyb3VuZCB1cA%3D%3D)
- [NixOS: Everything Everywhere all at once](https://www.youtube.com/watch?v=CwfKlX3rA6E&pp=ygUSbml4IG5vIGJvaWxlcnBsYXRl)
- [Nix from the ground up](https://www.youtube.com/watch?v=5D3nUU1OVx8&pp=ygUWbml4IGZyb20gdGhlIGdyb3VuZCB1cA%3D%3D)

These should be plenty to understand the basics of nix and nixos to get started
## What is NixOS
NixOS is a linux distribution and was created alongside nix to not just manage individual projects on your system but to also have a reproducible and unbreakable way of managing you entire system, there is also nixpkgs which is the package-manager for nixos and other unix-like systems

If you want to learn more, again i will mention the thesis or at least the videos to help you wrap your head around this system
## What is a Flake
A flake in NixOS can be considered as a main hub for all files, configurations and modules that you might want to use, for example if you are building a school then it would be wise to have a principal at the top telling coordinators what to do and when to do them, then they will tell teachers in their departments or sections of the school to do things this way by this time and in the end the teachers will do their job and this system ensures, as it should, that the students at the end get the result that they expect, to be bored out of their minds

In the same way a flake is the main link in any architecture you might want to setup on your system with many branching paths and sources of truth and so you give the flake something pivotal or trivial to control based on your narrative to take care of its task of branching things out, while the branches take care of the tasks that they are supposed to

But due to the modular and connected nature of flakes these can be used for other things as well such as getting the source code of a program from github, gitlab etc and then compiling it on your system or defining and setting up a docker container among other extensible things

If you were to look at my flake,

 ```
{
	 description = "Main Flake";
	 inputs = { nixpkgs.url = "nixpkgs/nixos-25.05"; };
	 outputs = { self, nixpkgs, ... }:
	 
    let
		lib = nixpkgs.lib;
    in {
		nixosConfigurations = {
			main-config = lib.nixosSystem {
				system = "x84_64-linux";
				modules = [ ./dwm_config.nix ];
			};
		};
	};
}
```

` description = "Main Flake"; `
- In the flake, it is not necessary, but you can define simple description of what it is supposed to do
- As you can see, I defined nothing

` inputs = { nixpkgs.url = "nixpkgs/nixos-25.05"; }; `
- This is the inputs attribute set where you can define all the inputs that the system might need to complete its function flow
- An attribute set is basically like a defined dictionary in python, you have key-value pairs in `{}`, by a defined dictionary i mean that in python you can define a variable and place a dictionary in there and then use it throughout your code, but in nix the variable is pre-defined such as `inputs` and all you have to do is define its settings for the flake to use
- In an attribute set the pairs put in must all be concluded with `;`, if that is not placed then nix will give an error on build or execution of any nix file
- In a flake, many options are available and you can go through them in the following places at your leisure
	- [NixOS Wiki](https://nixos.wiki/wiki/Flakes)
	- [Flakes Handbook](https://nixos-and-flakes.thiscute.world/other-usage-of-flakes/intro)
	- You could also use the `nix flake` command in the terminal to test different ways of running flakes
- In the config you see the option of `nixpkgs.url` and what that is, is a method of the nixpkgs class which points to the specific url from which NixOS will be pulling all repos from which all your packages will be installed
	- This specific option however is not necessary and if you dont know what to get then you can just do the following
		` inputs = { nixpkgs; }; `
		and it will just grab the latest versions of the packages you want to install

` outputs = { self, nixpkgs, ... }: `
- This option is here to take in all the inputs defined above to be used in the execution of the flake
- As it is defined,
	- `self` executes any flake related functions that might be deemed necessary upon a rebuild of the system, so basically the flake takes care of its own libraries and dependencies
	
	- `nixpkgs` gets all the packages that you have defined and then grabs those packages from the nixpkgs repo online and then compiles them on your system
	
	- `...` is there for posterity, if there is something else that is needed but you didnt know that it was needed, the `...` acts as a permission command to give NixOS control of the system to deal with any missing dependencies or modules on your behalf
	
	- `}:` at the end is how the output set is concluded

`nixosConfigurations`
- This does just as you would assume and handles all configurations on your system
- As it is defined,
	- `dwm-config` is the header that holds the config for my dwm setup
		- `system` is the system architecture of your CPU whether it be
			`x86_64`, `x86_32`, `aarch64`, `i686`, `powerpc64`, `riscv32`, `riscv64`, etc.
		- `modules` holds all the files for my dwm config
			- The module holds only one file because i have defined my entire config in that file and connected all other files/imports to that file so that I can keep my flake minimal and clean, but if you wish to do so then you can define the entire config for multiple configs all in this one flake, I have just seperated everything because thats what I want
	- In the same fashion, I have defined the other configs
## The Nix Language in Detail
In nix, the language, there are many nuances and differences compared to other more imperitive or procedural type of languages that many people are familiar with. Since it is a functional language the way of implementing code and furthermore can be quite alien to someone coming from a more normal background, a few examples have been given below to help you understand how things work here

### Normal file syntax
```
{ config, lib, pkgs, ... }:

{
	users.users.nixos = {
		isnormaluser = true;
		extragroups = [ "wheel" "libvrtd" "lp" ]
		shell = pkgs.fish;
	};
}
```

**Modules**
`{ config, lib, pkgs, ... }:`
- In the above example the first line is just a list of modules that nixos uses to build the system
	- `config`: This is used to connect multiple configuration files together into one main configuration, as i have done so for my config
	- `lib`: This points to the module and function library in nixos, this has modules that are used as a convenience to make the creation of a nix file simpler, this is not necessary in any sense but not using it for a large nix file, such as a package.nix, would make the task highly error-prone and unmaintainable
	- `pkgs`: This points to the package repo of nixos, this is used to install any and all packages and their configurations onto your system
	- `...`: This is used as a mechanism of both backwards and forwards compatibility for all modules and functions in the nixos ecosystem, so that a file.nix created five years ago is still able to work today and five years from now
- There are other top-level modules that exist and that are used but since there are thousands of them i cant go through all of them, even though there is no single place where you can look at a list of all the top-level modules, you can still try to search for what youre looking for in [here](https://search.nixos.org/options?channel=25.05&)

**Global Scope**
` `
- The empty space is actually not useless, it is the global scope in which all variables and functions are declared and then used in the code block below as i will show later

**The main function**
```
{
	...
}
```
- This is where all the functionality of the nix file is executed, it helps to think of it as the main function in C or GO, where if the code is not in here then it will not be executed

### A Configuration Example
The following is a more detailed example of the syntax, it can get a bit trippy so be sure to read thoroughly and take time understanding it
```
{ config, lib, pkgs, ... }
let
	t_val = true;
	path1 = /home/nixos/Documents/file.sh;
	
	final_path = if builtins.pathExists path1 then
		path1;
	else
		/home/nixos/Documents/new_file.sh;
	
	function_name = param1: param2: {
		networking = {
			hostName = param1;
			networkManager.enable = param2;
		};
	};
in
{
	boot.loader = { systemd-boot.enable = t_val;	}

	function_name "nixos" t_val

	system.activationScripts = {
		script1.text = builtins.readFile final_path;
	}
}
```
- The above example shows a more in-depth configuration more akin to something that you would write to define the settings of programs and services on you system

**Modules**
` { config, lib, pkgs, ... } `
- All the modules go at the top as discussed before

**Global Scope**
` let ... in `
- The `let ... in` expression is an interesting bit of functional syntax since it allows for the declaration of almost anything from variables to code snippets to entire functions
- The way this works is, is the user defined values that will be used later on in the main function
- In a normal language it would take the values, store them in the variables and wait until it is called and needs to be used, at that point the language will get the data and use it wherever needed
- In nix however and in the `let ... in` expression, the value is saved to the variable that is defined and then it is immediately passed to the main function where it is used, the storage step is completely skipped, that is why the `let ... in` expression is phrased as such
- Let, these values be placed, in, here as the variable names have been defined for them

**Variables**
` t_val = true; `
- It just contains the value `true` in the variable `t_val`

` path1 = /home/nixos/Documents/file.sh; `
- This shows the true purpose of using nix over another language
- Nix allows for the direct usage of paths as first-class citizens such as variables, conditionals etc and gets the data of the file specified to be used within the configuration directly
- When declaring a path, there is no need to place it in `'` or `"`, they are written as is in the form of either an absolute or relative path, in a nix file you shouldnt define a path, you should define a nix-path

**Conditionals**
` final_path = if builtins.pathExists path1 then `
- This shows how an `if ... else if ... else` statement is handled within nix
- In the statement a `builtins` function is used, these functions are provided by nix by default to aid in the usage of paths throughout a nix file, you can look at the list of all the `builtins` available in nix [here](https://nix.dev/manual/nix/2.28/language/builtins) and [here](https://noogle.dev/q?limit=100&page=1)

**Functions**
` function_name = param1: param2: { `
- In nix a function always returns (or is supposed to return) an `attribute set`
	- An `attribute set`, as defined beforehand, is just a `key-value pair`
	- Also because of this necessity of a valid output, there are two ways a function can be written in nix
	- The first method is what is shown above and explained below
- If you structure the function incorrectly then nix will give an error because the returned output was not in the form of an `attribute set`
- The way to make sure this occurs is really simple, look at what the function body looks like
- If you function, as shown above, has a single key with many values then the final result will be an attribute set and all you have to do is to place it all in one encompassing body with this `{...}` just like you would for a normal function in any other language
- However, if you are placing another function inside of this function, then the encompassing `{...}` should not be used as the interior function should return an attribute set, which in turn will be passed to the parent function, henceforth returning a valid output
- The second type of function will discussed later on in `Font Settings`

**The main function**
` { ... } `
- As is in C or C++ and other languages, nix also has a main function but you just write the `{}` without actually saying what it is or defining and inputs or outputs, nix takes care of that automatically - its a functional language, this is a function, whatever is placed in must be returned without any side-effects
- The main function code block is pretty self explanatory
- The `boot.loader` sets the boot loader settings
- The network setting function is executed pretty cleanly as `function_name "nixos" t_val(true)` which would then expand out to be the code defined in the function beforehand
- The `system.activationScripts` function just takes in a file and then executes it on startup before the user logs into the system

### Options and Sub-modules
- The actual methodology of when to place `equal_braces` and when to use a `.` is pretty simple
- In nix, there is a system of options and sub-modules that is used to get and assign the settings and configurations of all programs and services on your system
- A simple example of how these module trees can be structured is given below

```
option.module1.module1_1 = value;

or

option = {
	module1 = {
		module1_1 = value;
	}
}
```

- Both of these methods of defining an option are correct and I have done so the second way so that I can reduce redundant code
- For example, if we take the code below,

```
option.module1.module1_1 = value;
option.module1.module1_2 = 'value';
option.module1.module1_3 = 12;
option.module2.module2_1 = true;
option.module2.module2_2 = false;
option.module2.module2_3 = ./new_folder/some_file.c;
```

Then the above is correct, but it can also be clearly written as such, for better readability

```
option = {
	module1 = {
		module1_1 = value;
		module1_2 = 'value';
		module1_3 = 12;
	}
	module2 = {
		module2_1 = true;
		module2_2 = false;
		module2_3 = ./new_folder/some_file.c;
	}
}
```

- Some options have modules and some dont, like the description option as it only takes in a string value
- If you ever need to figure out how to change a setting for a specific program then you can always check ` man configuration.nix ` in your terminal and then search for the program or setting with `/` or you can go check out [mynixos](mynixos.com) or ask someone on the [nixos discourse](discourse.nixos.org)
- If even still you require a more deeper understanding of how all of this works and connects together, all the resources above are truly all you actually need to get started, but then again you can always watch more youtube videos - im sure that will never be counter-productive