# Overview
RESERVED FOR FUTURE GROWTH

Comments may not be in v1, due to scope.

## Comment data type
* Author - User ID not username to determine tier before rendered to end user
* Timestamp
* Points
* Text content (markdown)
* Comment ID - MUST BE UNIQUE!
* Parent ID - if root level, use Post ID
* Children IDs (array)

# Wishlist
* How do we implement this? Comments can happen at a higher interval than posts, so concurrency and server bandwidth will be an issue. Lots of reads and writes to a database.