**# Commenting on Posts**

**## Feature Overview **
The commenting feature allows users to add comments to individual posts. Each comment can be submitted dynamically and displayed immediately under the corresponding post. This functionality supports user interaction by letting users share their thoughts and engage with content on the platform.

## Implementation Details

    Dynamic Comment Box:
        Added a comment icon under each post. When clicked, it displays a comment form, which includes:
            A text input field for users to type their comments.
            A submit button to post the comment.

    JavaScript Logic:
        Event Listener: The comment icon toggles the visibility of the comment form, allowing users to open and close it.
        Comment Submission: An event listener on the submit button triggers the postComment function.
        Validation: Checks if the comment field is empty before submission, prompting users if no input is detected.
        Comment Display: Once a comment is posted, it is wrapped in a styled container and appended to the comment section under the respective post.

    

# Known Issues and Future Enhancements

    **Backend Integration:** Currently, comments are stored locally on the client side and do not persist after the page reload.
 Backend integration will enable permanent storage of comments.

    **Comment Modification** : Currently adding the ability to edit or delete comments, which allows users more control over their comments is not available yet.

    **Replying to comment ** : The user cannot reply to their comments yet.

   


