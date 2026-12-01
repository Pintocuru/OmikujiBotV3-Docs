## Q. Playing WordParty when an omikuji is displayed

![](../../../../images/23_OmikujiEdit-1792765783947.webp)

- This can be set when the step type in "Omikuji Settings" is **"WordParty"**.
- Entering text that matches a **"pattern"** set in an arbitrary WordParty template runs that WordParty effect.
  - Only the **WordParty ID is supported**; **it does not react to pattern matching**.
  - For pattern specifications, see the official OneComme documentation, [How to read and configure the WordParty editor](https://onecomme.com/docs/feature/wordparty-editor).

### Where is the WordParty ID?

(TODO: explain in text where the ID is located)

![|674x539](../../../../images/23_OmikujiEdit-1792765860095.webp)

### Notes when configuring

- Each package has patterns pre-written to trigger the dedicated WordParty **"OmikujiBOT WordParty 2.0"**.
  - Changing these patterns **may prevent the intended effects from running**.
  - In particular, because it affects package-specific behavior such as character effects, speech bubble effects, and sound effects, handle edits carefully.
- If you want to add your own WordParty, it is recommended to set a **unique pattern name** so it does not collide with existing patterns.
