## Using presets

The preset configs are located in `./configs/`. To change the active config, edit the `./metadata.desktop` file and replace the value of `ConfigFile=`:

```bash
ConfigFile=configs/<your_preferred_config>.conf
```

> [!NOTE]
> Changes to the login screen will only take effect when made in `/usr/share/sddm/themes/silent/`. If you've changed things in the cloned directory, copy them with `sudo cp -rf SilentSDDM/. /usr/share/sddm/themes/silent/`

<br/>

## Create your own config
Simply create a new `.conf` file under `configs/` and set it as the active config. If an empty/nonexistent file is provided, the default values will be used.

There are more than **TWO HUNDRED** options available for you to tweak. You can modify pretty much every part of the theme by changing their values. `Options` are divided into 21 `categories`. Each category represents an element in the screen (e.g., clock and username).

Categories are defined between `[brackets]`, followed by their respective options in the `option` = `value` format. Here's an example:

```ini
[LockScreen.Date]
display = true
format = dddd, MMMM dd, yyyy
font-family = RedHatDisplay
font-size = 14
font-weight = 600
color = #FFFFFF
margin-top = -15

[LoginScreen.LoginArea.Avatar]
shape = circle
border-radius = 35
active-size = 120
inactive-size = 80
inactive-opacity = 0.35
active-border-size = 0
inactive-border-size = 0
active-border-color = #FFFFFF
inactive-border-color = #FFFFFF
```

<a href="https://github.com/uiriansan/SilentSDDM/wiki/Options">Here's the list of all available options.</a> This list includes default values and brief descriptions for every option. You can also use the <a href="https://github.com/uiriansan/SilentSDDM/blob/main/configs/default.conf">default config</a> for reference.

<br/>

> [!IMPORTANT]
> Don't forget to test the theme after every change by running `./test`, otherwise you might end up with a broken login screen.

## Why so many options?
That's a good question, and the true answer is `I don't know`. I thought it would be easy to add an option for every variable in the code, but it turned out to be a pain in the ass. Seeking perfection (which later I figured was impossible for a SDDM theme), this supposedly quick project took months of my life, and honestly I think it would've been easier if I had written my own Display Manager instead.

**Pure QML is by far the worst experience I've ever had doing GUI programming.**
