[Installation](https://github.com/multigreg/autocar/blob/main/README.md#installation)

[Settings](#Settings)

# Overview
**Autocar is a plug-in for OmniFocus which adds a ‘Complete and Await Response’ command with automatic naming and tagging of new actions.**

The currently selected actions are marked as complete and corresponding actions are created to represent responses you are waiting for (for example, a reply to an email, or a delivery following an order).
[[https://github.com/multigreg/autocar/blob/main/Images/A1.png]]
[[https://github.com/multigreg/autocar/blob/main/Images/A2.png]]

## Run automatically or select options
The ‘Complete and Await Response’ command runs automatically using the default options for the new actions (defined in the plug-in’s settings file).

Hold down the ‘Option’ key to display the Options dialog for the new actions.

On macOS, due to a bug in OmniFocus at the time of writing, when using the menu it is necessary to hold down the ‘Option’ key _before_ clicking on ‘Automation’ in the menu bar. You can choose to add the ‘Complete and Await Reponse’ command to the OmniFocus toolbar to avoid this behaviour.

The plug-in has settings to make the Options dialog appear by default, separately on Mac, iPad, and iPhone ([see here](https://github.com/multigreg/autocar/wiki/Settings#showing-the-options-dialog-for-new-actions)). When these are enabled, the behaviour of the Option key is reversed: hold it down while running ‘Complete and Await Response’ to ignore the Options dialog and run the command automatically using the default options.

[[https://github.com/multigreg/autocar/blob/main/Images/B1.png]]
## Automatically apply tags
You can choose to apply the tags of the completed actions to the corresponding ‘waiting for’ actions.

This can be limited to a specific set of tags. By default, tags under ‘people’ and ‘businesses’ tag groups are used (see [tag settings](https://github.com/multigreg/autocar/wiki/Settings#tags-of-the-new-actions)).

[[https://github.com/multigreg/autocar/blob/main/Images/C1.png]]

Only ’Sophia’, which is a tag under ‘people’, is applied to the new ‘waiting for’ action (by default the ‘Waiting’ tag is also applied to all new actions).

[More information](https://github.com/multigreg/autocar/wiki/Automatically-apply-tags)
## Reference to the completed action in the note
The note of the new ‘waiting for’ action will contain a link to the corresponding completed action, and the date and time when it was completed.

In [Settings](#Settings) you can turn this behaviour off and customise the format of the date and time label.
## Automatic action names
The plug-in’s settings include rules for creating the name of a ‘waiting for’ action based on the keywords and tags present in the corresponding completed action. Any number of rules can be added and customised to individual workflows.

By default, rules are included for:
* making requests to other people (using the keywords ‘call’, ‘phone’, ‘ask’, ‘email’, ‘message’, or the ‘call’ tag);
* submitting items for approval (using the ’submit’ keyword or tag);
* placing orders for delivery (using the ‘order’ keyword or tag);
* the generic prefix ‘Waiting for response: ’ will be used if no keywords or tags are found. 

The first matching rule for each action name is used to create the name of the corresponding ‘waiting for’ action. A different matching rule can be selected in the Options dialog ([hold down the ‘Option’ key to open](https://github.com/multigreg/autocar/wiki#run-automatically-or-select-options)).

The following 7 actions are selected and ‘Complete and Await Response’ is run automatically: 5 separate rules create the names of the new actions.
[[https://github.com/multigreg/autocar/blob/main/Images/D1.png]]
[[https://github.com/multigreg/autocar/blob/main/Images/D2.png]]

[More information](https://github.com/multigreg/autocar/wiki/Automatic-action-names)
## Position of the new actions
New ‘waiting for’ actions are normally placed immediately after their corresponding completed actions.

Some responses can be considered optional and should not block other actions in sequential action groups from becoming available.

In this case, select ‘Optional’ as the response type in the Options dialog for the new actions: they will be placed outside of any sequential parent action groups.
[[https://github.com/multigreg/autocar/blob/main/Images/E2.png]]

[More information](https://github.com/multigreg/autocar/wiki/Position-of-new-actions)
## Settings
The behaviour of the plug-in and the default options for new actions can be [customised in the settings of the plug-in](https://github.com/multigreg/autocar/wiki/Settings).

Available settings include:
- whether the ‘Complete and Await Response’ command runs automatically or displays the Options dialog (holding the ‘Option’ key inverts this);
- different behaviours on macOS and iOS for automatic dates and displaying the Options dialog.