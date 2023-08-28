# General Preferences

- Setup the main hotkey to toggle CutBox (default <kbd>**Cmd**</kbd> + <kbd>**Shift**</kbd> + <kbd>**V**</kbd>)
- Launch on Login (start CutBox every time you login)
- Protect favorites (when you clear CutBox favorites are safe)

![](images/cutbox-general-prefs.png)

# Display

- Compact UI - only show the search bar until you start typing or press <kbd>up</kbd>.  Pressing <kbd>Enter</kbd> will paste whatever is at the top of CutBox history (the last thing copied or pasted)

- Color theme - select from a few different color themes.

![](images/cutbox-select-theme.png)

# Advanced 

- History Limit - limit how much CutBox stores, by default that's unlimited, so you may find things slowing down if you have too much in the history.  (You can see how much space is used by history items here too.)

- Clear History - options to clear history
    - Last 5 Min
    - Last 1 Hour
    - Last 24 Hours
    - Older than 7 days
    - Older than 30 days
    - Clear Entire History

- Join - when you paste from CutBox you can select multiple items and decide how they're joined together. (Newlines by default)  When you choose strings, you can use  <kbd>**Opt**</kbd> + <kbd>**Enter**</kbd> to add newlines.

- Wrap - You can also choose to wrap text around your pastes.

If you would like more flexibility for wrapping and joining text you can script CutBox with Javascript...

![](images/cutbox-advanced-prefs.png)

# Javascript

Use the Javascript REPL to check your `~/.cutbox.js` is working as you expected (Type `help` to list some useful commands)

- Reload your `~/.cutbox.js` script.
- Clear the REPL

![](images/cutbox-js-prefs.png)

[Read more about Javascript support](Javascript-support-in-CutBox)