The ‘Complete and Await Response’ command can apply the tags of the completed actions to the corresponding ‘waiting for’ actions. This can be selected in the Options dialog (press the ‘Option’ key when running the command) or made the automatic behaviour in the plug-in’s settings.

In the settings, you can limit this to a specific set of tags in your OmniFocus tag hierarchy, so that only the tags which are relevant to ‘waiting for’ actions are applied.

For example, you might want to reapply only the tags for specific people or organisations, since they help identify from who you are awaiting a response. Other tags, which were useful only for performing the completed action (the request), are discarded.

In the settings, you can specify multiple tags or tag groups as the filter. For each tag group, the plug-in takes into account all the tags it contains (down to the lowest level in the tag hierarchy).

# Example
1. In settings, the ‘People’ tag group and the ‘Important’ tag are specified as the filter:

   `const reappliedTagsFilter = [ 'People', 'Important' ]`
2. The tags are automatically applied to the new ‘waiting for’ actions with this setting:

   `const reapplyTags = true`
3. Actions to make requests to two people are tagged as follows:
[[https://github.com/multigreg/autocar/blob/main/Images/A1.png]]
   ‘Sophia’, ‘Carlos’, and ‘Vanessa’ are tags under the ‘People’ tag group.
4. The ‘Complete and Await Response’ command creates ‘waiting for reply…’ actions based on the ‘call…’, ‘ask…’, and ‘email…’ actions, reapplies only the relevant tags (’Sophia’, ‘Carlos’, ‘Vanessa’, ‘Important’), and adds the ‘Waiting’ tag.
[[https://github.com/multigreg/autocar/blob/main/Images/A2.png]]