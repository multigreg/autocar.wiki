The ‘Complete and Await Response’ command automatically creates a name for each new ‘waiting for’ action based on the name of the corresponding completed action.

The [Preferences](#preferences) text file can contain a list of rules to create new action names:
- When ‘Complete and Await Response’ runs automatically, the **first matching rule** in the list is applied to each new action. Therefore the rules should usually be ordered from most to least specific.
- When there are several rules which can be applied, they are available to **select in the Options dialog** for the new actions.
# Rule types
## Simple prefix
`rule.prefix("Waiting for response: “)`

Use at the end of the list of rules, in case more specific rules have not been matched.
## Basic keyword search
```
// For pattern: 'Email abc', returns 'Waiting for reply: abc'
rule.keyword("call|ask|email|message", "Waiting for reply: $<what>")
```
## Tag-based rule
The rule is triggered when specified tags are present on the action. When a tag group is specified, that tag and all the tags it contains are used to trigger the rule.
```
// For pattern: 'abc #call #Mike', returns 'Waiting for reply from Mike: abc'
rule.usingTags(
    ["call", "Call"],
    ["people", "People"],
    "Waiting for reply: ${what}",
    "Waiting for reply from ${who}: ${what}",
    true
)
```
## ‘Who-What’ rule
Search for keywords before the ‘who’ and the ‘what’ in the action name, in that order.

```
// For pattern: 'Call Sophia about abc' or 'Call to Sophia: abc', returns 'Waiting for reply from Sophia: abc'
rule.whoWhat(
    "(call|ask|email|message)( to)?",
    "about|regarding|re|for",
    "Waiting for reply from $<who>: $<what>"
)
```
## ‘What-Who’ rule
Search for keywords before the ‘what’ and the ‘who’ in the action name, in that order.

`rule.whatWho("order", "from|on", "Waiting for delivery from $<who>: $<what>")`
## Custom Regular Expression
Call `rule.customRegex()`. Provide a regular expression literal for pattern matching and a string for the replacement text.
```
// RegExp rule for completing 'Waiting for: …' actions, returns the same name
rule.customRegex(/(Waiting for.*?:( .+)?)/i, "$1”)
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