What follows is checklist that should be reviewed every time a PR is being prepared for review. Most of the steps can and should be performed as you develop a feature, but ensure you review this list for a final check.

### In your browser...
1. **Functionality checks**
   1. Open all pages and perform all actions that have been created or changed and check if the behavior is as expected. Do this step with the `Console` tab of the developer tools open to ensure that no errors occur.
2. **UX checks**
   1. Put yourself in the user's shoes or find someone to do this for you and slowly go through the functionality focusing only on the experience.
3. **UI checks**
   1. For pages that present data, check if the presentation works and looks good if:
      - There is no data (e.g., empty list) and
      - There is a lot of data (e.g., long paragraphs of text or many items in a list).
   2. For actions that require user input, check if everything works if invalid data is supplied.
4. **Performance checks**
   1. Perform step 1 and focus on the `Network` tab of the developer tools to ensure that the minimal amount of requests are made towards a server (recommendation: Before performing an action, imagine what the expected request will be and verify if this is the case).

### In your editor...
1. **Performance checks**
   1. Search your code for new subscriptions (e.g., `subscribe` invocation) and ensure they are handled correctly. See [link](https://stackoverflow.com/questions/38008334/angular-rxjs-when-should-i-unsubscribe-from-subscription) for guidance.
2. **Maintainability checks**
   1. Avoid using `any` and define explicit interfaces, especially for data retrieved from the server application.
   2. Angular components that have many inputs/outputs, little internal logic, and are barely reused should not exist.
   3. Scan code for duplication and remove it when appropriate (e.g., by adding a new service or component for major duplication across files or extracting a method within a file).
   4. Scan code for overly complex methods and reduce their complexity.
   5. Ensure all names are meaningful.

### When you are about to open a PR...
1. **Documentation checks**
   1. Define a **Change goal** heading and briefly summarize the goal of this PR in bullet points.
   2. Present screenshots of the changes, grouped around major use cases (e.g., authoring, analytics, learning, administration, monitoring). See [example PR](https://github.com/Clean-CaDET/platform-tutor-ui-web/pull/81) for guidance.
2. **Maintainability checks**
   1. Scan the changed folders and files and ensure that no unexpected changes were committed.