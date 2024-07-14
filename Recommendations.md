# Possible bugs of the application or clarifications

During testing the application, the following scenarios were found and should be clarified with their expected behavior:

1. Clarification:
>  If the user doesn't type any numbers into the bowls and hits the `Weigh` button, a list with equal measurement results appears. Should it be allowed to hit this button and see such a result? Or, would it be more user-friendly to disable the Weigh button if the bowls are empty or show an alert with the message that the bowls are empty?

2. Bug:
>  If the user doesn't type any number in one of the bowls and then hits the `Weigh` button, the measurement result indicates that there is a fake coin in the empty bowl. This behavior seems like a bug.

3. Clarification:
>  When the user types some numbers in the bowls, hits the `Weigh` button, sees some results, and then clicks on the Reset button, only the bowls are emptied, but the measurement results remain. For a more user-friendly experience, it would be better to have a button that resets both the bowls and the measurement (the entire game). Currently, to reset the game, the user needs to refresh the page, which is not intuitive.