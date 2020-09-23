# Oh My Zsh

[Oh My Zsh](https://github.com/ohmyzsh/ohmyzsh) is an open source, community-driven framework for managing your [zsh](https://www.zsh.org/) configuration.

## Themes

All the current themes can be found in the `themes/` directory in the oh-my-zsh distribution. [See list here](https://github.com/ohmyzsh/ohmyzsh/tree/master/themes).

In order to enable a theme, set `ZSH_THEME` to the name of the theme in your `~/.zshrc`, before sourcing Oh My Zsh; for example: `ZSH_THEME=robbyrussell`. If you do not want any theme enabled, just set `ZSH_THEME` to blank: `ZSH_THEME=""`

You can find a collection of screenshots and descriptions of themes that have been contributed to Oh My Zsh [here](https://github.com/ohmyzsh/ohmyzsh/wiki/Themes)

- To know your [current theme](https://github.com/ohmyzsh/ohmyzsh/issues/5725), simply run:

```console
echo $ZSH_THEME
```

**Themes may not be compatible with the windows terminal fonts. You should really try Bash(Ubuntu)/Zsh in Cmder!**

> However, if you want to try themes on the normal terminal, you will have to install new **fonts**. This can be done by [installing powerline fonts](https://gist.github.com/jchandra74/5b0c94385175c7a8d1cb39bc5157365e#install-powerline-fonts).
> Additionally, you can take a look at this [resolved issue](https://github.com/ohmyzsh/ohmyzsh/issues/5444) on GitHub.
> In my case, using the [agnoster](https://github.com/ohmyzsh/ohmyzsh/wiki/Themes#agnoster) theme with **DejaVu Sans Mono for Powerline** font did the job!

## Set up Bash(Ubuntu) in Cmder :fire: :fireworks:

> **NOTICE: You can find the original steps at [hirenchauhan2/bash-zsh-on-windows-cmder](https://github.com/hirenchauhan2/bash-zsh-on-windows-cmder)**

If you haven't installed bash on your **Windows 10**, then :point_right: [Follow this tutorial](http://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/)

If you don't have **Cmder**, get it from [here](http://cmder.net).

Launch **Cmder**, and press `Win + Alt + T` to open up the settings dialog for Tasks.

Alternatively you can open up the hamburger menu on the bottom right of the window and navigate to:
`Settings -> Startup -> Tasks`.

### Step 1

You create a new Task by clicking on the ‘+‘ Button at the bottom and enter the details.

### Step 2

The first input field of the dialog is the task name.
I named it `Ubuntu::bash` but the naming is completely up to you.
You can use double c
olons for grouping, so this would be the `Bash` task in the `Ubuntu` group. Cmder already comes with a `Bash` group containing entries for Bash on mintty (using Cygwin) and another one based on `git-for-windows`. To distinguish between the other Bashes and the ‘real’ Ubuntu thing, I simply chose to also opt into this naming scheme.

### Step 3

In the `Task parameters` input you can configure an icon
```
/icon "%USERPROFILE%\AppData\Local\lxss\bash.ico"
```

> _Sometimes the icon is not available in that directory. Try to look into this directory: `C:\Program Files\WindowsApps\CanonicalGroupLimited.UbuntuonWindows_VERSION\images` there. the `CanonicalGroupLimited.UbuntuonWindows_VERSION` would be different as per the installations. Or download the icon from internet_


### Step 4
In the `Commands` input field, you enter the command that this task should start. This is the actual call to Bash:

```
%windir%\system32\bash.exe ~ -cur_console:p5
```
Now you have **bash** in your **Cmder** console :fire:


# Set up Zsh in Cmder

Create a new task `Ubuntu::zsh`, but again the naming is up to you.

Same task parameters as for the Bash task and just added `-c zsh` to the command entry.

This will cause `Bash.exe` to start `Zsh` automatically.

The full line is:
```
%windir%\system32\bash.exe ~ -c zsh -cur_console:p5
```

Now just create new console by clicking on Green + button and select console as `{Ubuntu::zsh}` or `{Ubuntu::bash}` from first combobox and click on start enjoy :fire:

Now you can install [oh-my-ZSH](http://ohmyz.sh/) in your zsh for cool themes :sunglasses:


