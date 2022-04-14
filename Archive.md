# Action name rules syntax in pre-release version
The ‘Complete and Await Response’ command automatically creates a name for each new ‘waiting for’ action based on the name of the corresponding completed action.

The plug-in’s settings contain a list of rules to create new action names:
- When ‘Complete and Await Response’ runs automatically, the **first matching rule** in the list is applied to each new action. 
- When there are several rules which can be applied, they are available to **select in the Options dialog** for the new actions.

Types of rules:
- A **simple rule** is to add a **prefix text** to the name of the completed action. 
- **Complex rules** use regular expressions (RegExp) to match patterns in completed action names and make text substitutions to create the ‘waiting for’ action names.
## Plug-in settings
The `taskNameRules` setting is a list (an array) of rules enclosed in square brackets: either text prefixes or complex rules.

A simple prefix text is entered as a string, eg. `‘Waiting for response: ‘`.

A complex rule is represented by an array with two items separated by a comma:
- a regular expression literal, which specifies the pattern to match,
- a substitution string, which can include references (`$1`, `$2`, …) to the capture groups of the RegExp pattern.

The plug-in comes with the following rules:

```javascript
const taskNameRules = [
    [ /.*?(?:ask|call|email|message)\s(?:to\s)?(.+?)(?:\s+(?:to|for|about|regarding|re)\W+|—|\W{2,})(.+)/i , 'Waiting for reply from $1: $2' ],
    [ /.*?(?:ask|call|email|message)\W+(.+)/i , 'Waiting for reply: $1'],
    [ /.*?(?:order)(?:\s(?:of|for))?\W+(.+)/i , 'Waiting for delivery: $1'],
    'Waiting for response: ',
    'Waiting for: '
]
```

- Rule 1 matches the pattern ‘… Call [person] about [subject]’ and creates a new action name ‘Waiting for reply from [person]: [subject]’. The keyword before [person] can be: `ask`, `call`, `email`, `message`. The keyword between the [person] and the [subject] can be: `to`, `for`, `about`, `regarding`, `re`, or at least 2 symbols or spaces (for example: a colon and a space `: `, two dashes `—-`, etc), or a long em-dash `—`.
- Rule 2 is a simplified version of rule 1 used when only the first keyword (eg. ‘Email’) is detected.
- Rule 3 matches the pattern ‘… Order [something]’ or ‘… Order of/for…’ and creates a ‘Waiting for delivery: [something]’ action name.
- Rule 4 is a simple prefix used automatically when the previous complex rules don’t apply, and Rule 5 is an alternative which can be selected in the Options dialog.

### Example
We have the completed the following requests.
[[https://github.com/multigreg/autocar/blob/main/Images/D1.png]]
When the ‘Complete and Await Response’ command is run automatically, the following ‘waiting for’ actions are created.
[[https://github.com/multigreg/autocar/blob/main/Images/D2.png]]
All the actions in the ‘Messages’ group, except for ‘Call Vanessa’, have matched the first rule and created ‘Waiting for reply from [_person_]: …’ actions. This is because there is a keyword (’to’, ‘about’, ‘for’) or symbol (‘: ’, ‘—‘) between the person’s name and the subject of the request.

The ‘Call Vanessa' action has matched the second rule and created a ‘Waiting for reply: …’ action.

The actions in the ‘Orders’ group have matched the third rule and created ‘Waiting for delivery: …’ actions.