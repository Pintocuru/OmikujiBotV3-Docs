## Q. How do I check the omikuji behavior in the Editor?

![](../../../../images/23_OmikujiEdit-1792765258401.webp)

- This setting can be used for comment events, timer events, and scenarios alike.
- "Omikuji Settings" has a **preview display** on the left, where you can check the actual displayed content.
- If you have set placeholders or evaluation blocks, and they are written correctly, the **converted text is reflected in the preview**.
  - If the description is wrong, it is not converted and is shown as-is, which helps you verify that it is written correctly.
  - If you use placeholder reserved words, they are converted to the corresponding content.
  - Example: `<<user>>, <<hello>>` -> `[User name], nice weather today`
- If multiple candidates are set for a placeholder, **one is randomly chosen and displayed**.
  - In that case, **weights (probability settings) are not reflected and the choice is fully random**.
