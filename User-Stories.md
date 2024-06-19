
***
# Posts

**Logged in users will have full CRUD access to create posts of 3d comments using GLTF files.**

* **CREATE**
    * Users can create their own posts, that include a piece of 3D content, and a description.

* **READ**
    * Users can see any publicly available posts.

* **UPDATE**
    * Using the gear icon on a post, a user is able update a post. They're unable to update the content, but can update the description, after which, a post will display the date that it was edited.

* **DELETE**
    * Using the gear icon on a post, a user is able to delete any of their own posts.

# Comments

**Logged in users will have full CRUD access to commenting on any publicly available posts, as well as responding to other comments.**

* **CREATE**
    * Users can create their own comments on any post that they see. Users may also respond to the comments on their own posts, or others.

* **READ**
    * Users can see any comments attached to a public post.

* **UPDATE**
    * Users are able to edit any comment that they make, after which point, it will be marked as edited.

* **DELETE**
    * Users may wish to delete any comment they own, which would null out the content, however responses will still be visible.

# Channels

**Logged in users will have the ability to automatically create channels when the use a '#' in their post.**

* **CREATE**
    * Users will automatically create channels by using the '#' character in their posts.

* **READ**
    * Users will be able to see all posts associated with a channel.

* **UPDATE**
    * Channels will be automatically created, and their name will be determined by posts. As such, a channels content will automatically update as new posts are created, however no user will "own" a channel, and there will be no ability to edit a name or description.

* **DELETE**
    * Channels will be automatically deleted if there are no longer any posts in it.

# Reactions and Likes

**Logged in users can leave emojis as reactions to posts and comments, as well as like posts and comments.**

* **CREATE**
    * Users can leave any of the available emojis on any post or comment as a reaction, or leave a like, which will increment the like counter.

* **READ**
    * Users should be able to see reactions left by other users as well as the amount of likes on any post or comment.

* **DELETE**
    * Users are able to delete any reactions that they leave, and unlike anything they may have liked.