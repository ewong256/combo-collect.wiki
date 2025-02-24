 # User Stories
## Users Feature
### Sign Up / Login
As a signed out user there should be a clear location where a user can sign up or login to the app.

Acceptance Criteria:
Users are clearly able to find and use login / signup features when logged out.

### Signed In
As a signed in user there should be a clear location where the user can access uploaded clips and collections.

Acceptance Criteria:
Locations where clips and collections can be accessed and interacted with are clear and user friendly.

##  Clips Feature
###  View Clips of Combos
As a user, I want to browse available combo clips so that I can watch different combos and learn from them.

Acceptance Criteria:

Users can see a list of all uploaded combo clips.
Each clip has details like title, description, uploader, and upload date.
Clicking on a clip plays the video.

### Upload a Clip for a Combo
As a user, I want to upload my own combo clips so that I can showcase my skills or contribute to the community.

Acceptance Criteria:

Users can upload a video clip by providing a title, description, and video file.
The clip is stored and accessible via AWS S3 (or another storage solution).
The clip is linked to the user who uploaded it.

### Edit a Clip of a Combo
As a user, I want to edit the details of my uploaded combo clip so that I can update the title or description.

Acceptance Criteria:

Users can edit their own clips’ titles and descriptions.
Only the original uploader can modify a clip.
Changes are reflected in the clip’s details.

###  Delete a Combo Clip
 As a user, I want to delete my own combo clips so that I can remove outdated or unwanted videos.

 Acceptance Criteria:

Users can delete their own clips.
Once deleted, the clip is removed from collections but does not affect other clips.

##  Collections Feature
###  View Collections of Combos
 As a user, I want to browse available collections of combo clips so that I can discover curated sets of combos.

Acceptance Criteria:

Users can see a list of collections created by others.
Each collection has a title, description, and the number of clips inside.

###  Create a Combo Collection
 As a user, I want to create my own collection of combo clips so that I can organize and save my favorite combos.

 Acceptance Criteria:

Users can create a new collection with a name and description.
Users can add existing clips to their collection.
Only the creator can manage the collection.

###  Edit a Combo Collection
 As a user, I want to edit my own collections so that I can rename them or update the clips inside.

 Acceptance Criteria:

Users can update the collection’s name or description.
Users can add or remove clips from their collection.
Only the owner of the collection can make changes.

###  Delete a Combo Collection
 As a user, I want to delete my own collections so that I can remove unnecessary or outdated ones.

 Acceptance Criteria:

Users can delete their own collections.
Deleting a collection does not delete the clips inside it, only the collection itself.