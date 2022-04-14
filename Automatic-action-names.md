__[Page under construction]__

The preferences text file can contain rules to create the name of each ‘waiting for’ action based on its corresponding completed action. The rules are applied in order to each completed action and the first matching rule is used.

## Simple prefix
`rule.prefix("Waiting for response: “)`

Use at the end of the list of rules, in case more specific rules have not been matched.
## Basic keyword search
```
// For pattern: 'Email abc', returns 'Waiting for reply: abc'
rule.keyword("call|ask|email|message", "Waiting for reply: $<what>")
```
## Tag-based rule
The rule is triggered when specified tags are present on the action. When a tag group is specified, all the tags it contains are used.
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