What follows is checklist that should be reviewed every time a PR is being prepared for review. Most of the steps can and should be performed as you develop a feature, but ensure you review this list for a final check.

### In your browser:
1. **Functionality checks**
   - Open all pages and perform all actions that have been created or changed and check if the behavior is as expected. Do this step with the `Console` tab of the developer tools open to ensure that no errors occur.
2. **UX checks**
   - Put yourself in the user's shoes or find someone to do this for you and slowly go through the functionality focusing only on the experience.
3. **UI checks**
   - For pages that present data, check if the presentation works and looks good if:
      - There is no data (e.g., empty list) and
      - There is a lot of data (e.g., long paragraphs of text or many items in a list).
   - For actions that require user input, check if everything works if invalid data is supplied.
4. **Performance checks**
   - Perform step 1 and focus on the `Network` tab of the developer tools to ensure that the minimal amount of requests are made towards a server (recommendation: Before performing an action, imagine what the expected request will be and verify if this is the case).

### In your editor:
1. **Performance checks**
   - Search your code for new subscriptions (e.g., `subscribe` invocation) and ensure they are handled correctly. See [link](https://stackoverflow.com/questions/38008334/angular-rxjs-when-should-i-unsubscribe-from-subscription) for guidance.
2. **Maintainability checks**
   - 

When you are about to open a PR:
* https://github.com/Clean-CaDET/platform-tutor-ui-web/pull/81