The plug-in’s settings control the behaviour of the ‘Complete and Await Response’ command and the default options for the new actions.
# Changing the settings
## On macOS
- Right-click (or Control-click) on the plug-in file (`autocar.omnifocusjs`) and select ‘Show Package Contents’.
- In the `Resources` folder, open the file `Autocar settings.txt` in a text editor.

## On iOS & iPadOS
The Files app does not support opening package folders. Instead, the plug-in includes a command to save a copy of the settings file. 

In OmniFocus:
1) In Settings, enable ‘Developer Mode’.
2) On the Home screen, tap on the Automation icon and tap 'Automation Console’.
3) Paste and run the following command:
`PlugIn.find("com.multigreg.omnifocus.autocar").library("settingsLib").settingsFileSaveAs()`
4) When the ’Save As’ sheet opens, navigate to the folder which contains the plug-in (file `autocar.omnifocusjs`).

When the plug-in loads with OmniFocus (on both iOS/iPadOS and macOS), it will use the settings file present in the same folder as the plug-in; if it is not found it will use the settings file inside the plug-in package.


# List of settings
## The ‘waiting’ tag of new actions

| setting | value | description |
| :--- | :--- | :--- |
| `waitTagID` | a string | The OmniFocus ID of the tag. This can be found by using the ‘Copy as Link’ command on the tag. |
| `waitTagName` | a string | The name of the tag, or part of the name. The nearest match will be used, using the same functionality as the tag selection control in OmniFocus. |

The `waitTagID` value will be used in priority, if it is empty (`""`) the `waitTagName` value will be used instead. If both settings are empty or no matching tags are found, the plug-in will create a tag called `waiting` by default.

| setting | value | description |
| :--- | :--- | :--- |
| `applyWaitTag` | `true` or `false` | Whether to apply the chosen ‘waiting’ tag to the new actions. |
| `placeWaitTagFirst` | `true` or `false` | Whether to place the ‘waiting’ tag before any other tags copied from the completed actions.  |
 
## Tags of the new actions
The tags of the completed actions can be applied to the corresponding ‘waiting for’ actions. This can be restricted to a specific set of tags.

| setting | value | description |
| :--- | :--- | :--- |
| `reapplyTags` | `true` or `false` | Whether to apply the tags of each completed action to its corresponding ‘waiting for’ action. |
| `reappliedTagsFilter` | an array of strings | Only reapply the tags specified in this list. Enter tag IDs or names. The tags contained in each tag group (down to the lowest level of the hierarchy) will be automatically included. Enter `[]` for no restrictions. Example: `['People', 'Important', 'g8LToQ3AQpK’]`  |

## Names of ‘waiting for’ actions
The settings text file can contain a list of rules to create the name of each ‘waiting for’ action based on the name of the corresponding completed action. The rules are applied to each action in order and the first matching rule is used.

Rules are specified by calling rule types and specifying parameters. For example:

```
// For pattern: 'Email abc', returns 'Waiting for reply: abc'
rule.keyword("call|ask|email|message", "Waiting for reply: $<what>”)

// add a prefix text, applied if no other rule matches
rule.prefix("Waiting for response: “)
```


More details on available rule types in: [Automatic action names](https://github.com/multigreg/autocar/wiki/Automatic-action-names)
## Notes of ‘waiting for’ actions
| setting | value | description |
| :--- | :--- | :--- |
| `noteLink` | `true` or `false` or a string| Whether to add a link and timestamp to the corresponding completed action in the note of each ‘waiting for’ action. `true` uses the default format for the note. A text string specifies a custom note content and format of the timestamp. |
| `transferNote`| `true` or `false` | Whether to transfer the note of the completed action to the 'waiting for' action (as plain text, due to a limitation of the OmniFocus API). |
### Examples of custom notes
`noteLink = '${timestamp("Full", "Short")} — completed: ${link}’`

`noteLink = '${timestamp("E d MMM, HH:mm")} — completed: ${link}’`


The `link` variable contains the OmniFocus URL to the completed action.
The `timestamp()` function takes either:
- an argument for the date format and, optionally, an argument for the hour format — possible values are: `"Short"`, `"Medium"`, `"Long"`, `”Full”` which correspond to the system settings;
- a string specifying the entire format of the date and/or time; see the [Omni Automation withFormat() documentation](https://omni-automation.com/shared/formatter-date.html).

## Defer and due dates
Settings for defer dates:

| setting | value | description |
| :--- | :--- | :--- |
| `setDeferDate` | `true` or `false` | Whether to set a defer date for the ‘waiting for’ action when the plug-in action is run directly. |
| `setDeferDateInDialog` | `true` or `false` | Whether to preselect a default defer date in the Options dialog. |
| `deferDaysLater` | an integer number | The number of days from now for the defer date. The default time for defer dates in OmniFocus preferences/settings will be used. |
                      
There are identical settings for due dates:     

| setting | value | description |
| :--- | :--- | :--- |
| `setDueDate` | `true` or `false` | Whether to set a due date for the ‘waiting for’ action when the plug-in action is run directly. |
| `setDueDateInDialog` | `true` or `false` | Whether to preselect a default due date in the Options dialog. |
| `dueDaysLater` | an integer number | The number of days from now for the due date. The default time for due dates in OmniFocus preferences/settings will be used. |

## Showing the Options dialog for new actions

| setting | value | description |
| :--- | :--- | :--- |
| `macShowDialog` | `true` or `false` | Whether to show the Options dialog when running on macOS. |
| `iPadShowDialog` | `true` or `false` | Whether to show the Options dialog when running on iPadOS. |
| `iOSShowDialog` | `true` or `false` | Whether to show the Options dialog when running on iOS. |
