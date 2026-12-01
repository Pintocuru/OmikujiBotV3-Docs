## Q. I want to restrict specific users

Use this when you do not want to block a user (such as a streamer) in OneComme, but you do not want their omikuji to trigger.

1. In the OmikujiBOT Editor, open Comment Events > Trigger Condition Settings
2. Select "User name" under "Trigger condition to apply"
3. Enter the user name to apply
   1. This is a regex match. To restrict, prefix it with ! and use a negative specification.
   2. You cannot specify it by the OneComme `userId`.
   3. If it is not a negative specification, it becomes "apply only to that user".
   4. To filter by attributes such as streamer or moderator, see [Q. I want it to trigger for members only](./faq_MemberPage.md).
