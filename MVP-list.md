**Capstone**

# **MVP Features**
### User authentication
* Guests can sign up.
* Existing users can log in.
* Users can view a profile page with their characters.

### Data forms
A guest or logged-in user should be able to fill out a form that allows them to track their data, while logged-in users will be able to edit and delete their postings, guests will only be able to post.
* User (int: user_id)
* Description (string)
* Location (string)
* Time Spent
* Party members (int, can be null)
* Buffs (int)
* Guests only: character details

### Character Creation
A logged-in user can view a profile page and create, edit, and remove characters that can then be selected when filling out form data for the above feature.

### Search by class, location, or other various details
* Default search feature, users and guests should be able to search by location, filter by class, level, character stats, etc.