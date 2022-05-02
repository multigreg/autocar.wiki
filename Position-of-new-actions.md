By default, the ‘Complete and Await Response’ command places the new ‘waiting for’ actions immediately after the corresponding completed actions for the ‘requests’.

This is usually the desired position, since the ‘waiting for’ actions remain in the same action group which may represent a logical section of the project. When the parent action groups are of ‘parallel’ type, this does not interfere with the availability of the other actions. 

There is one situation where you may want to place a ‘waiting for’ action elsewhere: when the ‘request’ action is in a _sequential_ action group, and the response is _optional_ — you still want to record that you made the request, but if you don’t receive a response it doesn’t prevent you from completing any part of the project. In this case, the ‘waiting for’ action shouldn’t block any other actions in the sequence from becoming available.

For this kind of response action, you can choose ‘Optional’ as the response type in the Options dialog. The response action is then placed after any sequential action groups which contained the request action.
# Example
Consider the following multi-step project. Some of the action groups are _sequential_ — they are indicated by a vertical arrow in their name.
[[https://github.com/multigreg/autocar/blob/main/Images/E1.png]]
During the editing stage of the blog post, you need to ask colleagues to review it. Sophia’s approval and feedback is necessary before making final edits. You use ‘Complete and Await Response’ in the normal way; the ‘waiting for response’ action must be marked complete before the ‘Final edits’ action becomes available.

In contrast, you want to let Carlos know he can suggest changes to the text, but you can move forwards without his reply. You then select ’Optional’ as the response type in the Options dialog. The ‘waiting for reply…’ action is placed after the entire ‘Prepare a blog post’ sequence. At some point, you will drop the response action if Carlos doesn’t reply.
[[https://github.com/multigreg/autocar/blob/main/Images/E2.png]]
[[https://github.com/multigreg/autocar/blob/main/Images/E3.png]]