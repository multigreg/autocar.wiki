The ‘Complete and Await Response’ command automatically creates a name for each new ‘waiting for’ action based on the name of the corresponding completed action.

The [Settings](https://github.com/multigreg/autocar/wiki/Settings) text file can contain a list of rules to create new action names:
- When ‘Complete and Await Response’ runs automatically, the **first matching rule** in the list is applied to each completed action. Therefore the rules should usually be ordered from most to least specific.
- When there are several rules which can be applied, they are available to **select in the Options dialog** for the new actions.
# Rule types
## Simple prefix
This rule matches _any_ text. In the ‘waiting for’ action, this text is preceded by the prefix string.

`rule.prefix("Waiting for response: “)`

Use at the end of the list of rules, in case more specific rules have not been matched.
### Example
| Completed action | ‘Waiting for’ action |
| :--- | :--- |
| eBay listing | Waiting for response: eBay listing |
## Basic keyword search
If one of the specified keywords are used, the text that follows is used in the ‘waiting for’ action name. Use a space or [punctuation](#punctuation) after the keyword.  
```
rule.keyword("call|ask|email|message", "Waiting for reply: $<what>")
```
### Example
| Completed action | ‘Waiting for’ action |
| :--- | :--- |
| Email abc | Waiting for reply: abc |
| Message: abc | Waiting for reply: abc |
## Tag-based rule
This rule is triggered when specified tags are present on the action. When a tag group is specified, that tag and all the tags it contains are used to trigger the rule.
```
rule.usingTags(
    ["call", "Call"],
    ["people", "People"],
    "Waiting for reply: ${what}",
    "Waiting for reply from ${who}: ${what}",
    true
)
```
### Parameters
1. Tags which specify ‘what’ type of request. Enter a tag name or an array of tag names; tags contained in corresponding groups will be included. The first matching tag of the action is used.
2. Tags which specify ‘who’ the request is made to. Enter a tag name or an array of tag names; tags contained in corresponding groups will be included. The first matching tag of the action is used.
3. The name of the ‘waiting for’ action when a ‘what’ tag is found but a ‘who’ tag is absent on the completed action.
4. The name of the ‘waiting for’ action when a ‘what’ tag and a ‘who’ tag is found on the completed action.
5. Whether to remove emoji symbols when inserting a tag name in a ‘waiting for’ action name. Enter `true` or `false`. Is `false` by default.
### Example
[call] is a tag and the tag [Sophia] is under the [people] tag group.
| Completed action | ‘Waiting for’ action |
| :--- | :--- |
| abc [call] [Sophia] | Waiting for reply from Sophia: abc |
## ‘Who-What’ rule
This rule searches for keywords (or [punctuation](#punctuation)) before the ‘who’ and the ‘what’ in the action name, in that order.

```
rule.whoWhat(
    "(call|ask|email|message)( to)?",
    "about|regarding|re|for",
    "Waiting for reply from $<who>: $<what>"
)
```
### Examples
| Completed action | ‘Waiting for’ action |
| :--- | :--- |
| Call Sophia about abc | Waiting for reply from Sophia: abc |
| Email to Sophia: abc | Waiting for reply from Sophia: abc |
| Email @Sophia: abc | Waiting for reply from Sophia: abc |
## ‘What-Who’ rule
This rule searches for keywords (or [punctuation](#punctuation)) before the ‘what’ and the ‘who’ in the action name, in that order.

`rule.whatWho("order", "from|on", "Waiting for delivery from $<who>: $<what>”)`

### Examples
| Completed action | ‘Waiting for’ action |
| :--- | :--- |
| Order printer on Amazon | Waiting for delivery from Amazon: printer |
| Order printer @Amazon | Waiting for delivery from Amazon: printer |
| Order food from my grocery store | Waiting for delivery from my grocery store: food |
## Custom Regular Expression
Call `rule.customRegex()`. Provide as arguments a regular expression literal for pattern matching and a string for the replacement text.
```
// RegExp rule for completing 'Waiting for: …' actions, returns the same name
rule.customRegex(/(Waiting for.*:.*)/iu, "$1")
```
## Custom function
Call `rule.customFunction()`. Provide as argument a custom JavaScript function which:
- takes the completed action (task) as its argument;
- returns the ‘waiting for’ action name or `null` to indicate that the rule doesn’t match.

Optionally, the second argument is a label which will appear in the rule list in the Options dialog.

Simplified example:
```
const myRule = (task) => {
    // check for some properties of the task
    if task.name {
        return `Waiting for reply: ${task.name}`
    }
}
rule.customFunction(
    myRule,
    "Waiting for reply: …"
)
```
# Punctuation
The text-based rules (keyword, Who-What, and What-Who) support using punctuation characters instead of words or spaces to separate certain parts of the action name.

One or more of the following characters (in a sequence without any whitespace characters in between), are allowed:
* `:` (colon)
* `>` (greater-than sign)
* `—` (em dash)
* at least two consecutive `-` (hypen) signs

In addition, the above characters can be preceded by any number of `-` (hyphen) signs.

These single characters or sequences can have whitespace characters before and after them.

In the ‘Who-What’ and ‘What-Who’ rules, the ‘who’ part can be marked by preceding it with the `@` (commercial at) character. To prevent this so that the ‘@‘ symbol is included in the ‘who’ text, precede it with one of the punctuation options above. Example: `Message:@multigreg`.

## Example
The following action names will be transformed by a ‘Who-What’ rule to exactly the same ‘waiting for’ action name:
* Call Sophia about strategy
* call Sophia: strategy
* call@Sophia:strategy
* call>Sophia>strategy

The result will be: ‘Waiting for reply from Sophia: strategy’.
