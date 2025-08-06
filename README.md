# Web Development Final Project - *SkillSwap*

Submitted by: **Atuh Fon**

This web app: **A community platform for skill exchange where users can create posts offering skills they can teach and request skills they want to learn. Users can interact through upvotes and comments, with personalized profiles to showcase their expertise.**

Time spent: **12** hours spent in total

## Required Features

The following **required** functionality is completed:

- [x] **Web app includes a create form that allows the user to create posts**
  - Form requires users to add a post title
  - Forms should have the *option* for users to add: 
    - additional textual content
    - an image added as an external image URL
- [x] **Web app includes a home feed displaying previously created posts**
  - Web app must include home feed displaying previously created posts
  - By default, each post on the posts feed should show only the post's:
    - creation time
    - title 
    - upvotes count
  - Clicking on a post should direct the user to a new page for the selected post
- [x] **Users can view posts in different ways**
  - Users can sort posts by either:
    -  creation time
    -  upvotes count
  - Users can search for posts by title
- [x] **Users can interact with each post in different ways**
  - The app includes a separate post page for each created post when clicked, where any additional information is shown, including:
    - content
    - image
    - comments
  - Users can leave comments underneath a post on the post page
  - Each post includes an upvote button on the post page. 
    - Each click increases the post's upvotes count by one
    - Users can upvote any post any number of times

- [x] **A post that a user previously created can be edited or deleted from its post pages**
  - After a user creates a new post, they can go back and edit the post
  - A previously created post can be deleted from its post page

The following **additional** features are implemented:

* [x] User Authentication System
  - Secure login/logout functionality
  - Protected routes for authenticated actions
  - Profile creation requirement before posting or commenting (not sure which oone)
* [x] User Profiles
  - Personal bio section
  - Skills showcase
  - Profile picture support
  - View of user's posts history
  - Editable profile information
* [x] Enhanced UI/UX
  - Responsive design for all screen sizes
  - Loading states for async actions
  - Visual feedback for user interactions
  - Error handling with user-friendly messages
## Video Walkthrough

Here's a demo of SkillSwap in action:

<img src='SkillSwap.gif' title='Video Walkthrough' width='' alt='Video Walkthrough' />

GIF created with:
- [EzGIF](https://ezgif.com/) for Windows

## Challenges

- **Authentication Flow**: Implementing the Supabase auth system required careful handling of session states and protected routes. The most complex part was ensuring profile creation was required before posting.
- **Real-time Updates**: Getting upvotes and comments to update without page refreshes involved learning about Supabase's real-time subscriptions and React state management.
- **Image Handling**: Implementing responsive image display with proper error handling for invalid URLs required creating custom image components with fallback UI.
- **Database Relationships**: Setting up the proper foreign key relationships between posts, comments, likes, and profiles took several iterations to get right.
## License

    Copyright [2025] [Atuh Fon]

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

        http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
