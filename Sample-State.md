``` javascript 
{
  entities: {
    videos: {
      1: {
        id: 1,
        title: "funny cat compilation",
        uploader_id: 1,
        description: "Here's some funny cats to get you through the day", 
        comment_ids: [1]
      },
      2: {
       id: 2,
        title: "cute dog compilation",
        uploader_id: 2,
        description: "Some cute dogs to brighten up your week", 
        comment_ids: [2]
      },
      3: {
        id: 3,
        title: "1 hour mega-pet compilation",
        uploader_id: 3,
        description: "Awesome pets!", 
        comment_ids: [3]
      }
    },
    users: {
      1: {
        id: 1,
        email: "cat_lover@yahoo.com",
        username: "loves_cats"
      },
       2: {
        id: 2,
        email: "dog_lover@gmail.com",
        username: "dogs_rule_everything_around_me"      
      },
       3: {
        id: 3,
        email: "pet_lover@aol.com",
        username: "lover_of_pets"      
      }
    },
    comments: {
      1: {
        id: 1,
        body: "the cat at 1:03 is the cutest, omg!",
        commenter_id: 3,
        video_id: 1;
      },
       2: {
        id: 2,
        body: "these puppers are definitely good doges",
        commenter_id: 3,
        video_id: 2;
      },
       3: {
        id: 3,
        body: "I didn't know a bear could be a pet, cool!",
        commenter_id: 2,
        video_id: 3;
      },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    videoForm: ["description cannot be blank", "title cannot be blank"],
    commentForm: ["body cannot be blank"]
  },
  session: { currentUserId: 2 }
}
