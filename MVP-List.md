# Medium

1.  Hosting on Heroku
2.  New account creation, login, and guest/demo login
3.  Should have a demo user function
4.  Stories (2 days)
    *   should have:
        *   id
        *   user_id
        *   title
        *   subtitle
        *   body
        *   date
        *   claps
        *   comments
    *   While posting, should be able to:
        *   #this is create
        *   upload image
        *   search image from database
        *   add video via video link
        *   add embed contents
        *   add separator line
        *   auto save as draft
        *   publish
    *   After post, story should be able to be:
        *   update: edited
        *   delete: deleted
        *   read1: render on show page
        *   read2: part of the potential feed
    *   While reading, should have functions:
        *   Dismiss this story
        *   Mute this author
        *   Mute this publication
        *   Report this story
5.  Commenting on stories (.5 day... hopefully)
    *   Should have:
        *   author_id
        *   body
        *   date
        *   claps
        *   tags
        *   comment
6.  Follows and feed (1day)
    *   Relationship between author and followers:
        *   each author should have many followers
        *   each user should also be able to follow many authors
    *   Feed should:
        *   be rendered on the entry page
        *   get a collection of stories from followed authors
        *   should also render stories based on:
            *   reading history
            *   topics followed
        *   Each story on the feed should render:
            *   author logo
            *   author
            *   topic
            *   title
            *   date
            *   read time
        *   Each feed should have the drop down functions:
            *   note: turn it into reusable component.
            *   Dismiss this story
            *   Mute this author
            *   Mute this publication
            *   Report this story
7.  Claps should: (.5 day again, hopefully)
    *   belongs to one story, each story should have many likes
    *   has one liker
    *   Each author should have many likers based through each stories
8.  Production README
9.  Bonus: Drafts
10.  Bonus: Topics/categories
11.  Bonus: Bookmarks