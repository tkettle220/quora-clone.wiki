# Sample State

```js
{
  entities: {
    questions: {
      1: {
        id: 1,
        body: "If you were offered one hundred million dollars in exchange for one year of your life, would you accept?",
        author_id: 11,
        likes: 12,
        // current_user_likes allows us to know whether to post or delete a user's like!
        current_user_likes: 0,
        topics: []
      },
      2: {
        id: 2,
        body: "As a programmer, what is your favorite motto?",
        author_id: 25,
        likes: 45,
        current_user_likes: 1,
        topics: []

      },
      3: {
        id: 3,
        body: "Is a magnetic field of 10^20 Tesla possible?",
        author_id: 25,
        likes: 16,
        current_user_likes: 1,
        topics: [1]
      }
    },
    answers: {
      1: {
        id: 1,
        body: "sure",
        question_id: 3,
        author_id: 23,
        likes: -4,
        current_user_likes: -1
      }
    },
    comments: {
      1: {
        id: 1,
        body: "Nothing is particularly hard if you divide it into small jobs. - Henry Ford",
        question_id: 2,
        author_id: 23,
        likes: -4,
        current_user_likes: -1
      },
      2: {
        id: 2,
        body: "Do you die a year earlier than you would, or do you just like, go into a coma for a year starting now?",
        question_id: 1,
        author_id: 23,
        likes: 6,
        current_user_likes: 1
      },
    },
   topics: {
      1: {
        id: 1,
        name: "Time(physics)",
        description: "Concepts, theories, descriptions, and accounts of "time". This is not a topic for cell phone programming, twitter, or other tangentially-related questions.",
        num_followers: 73,495
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
      }
      23: {
        id: 23,
        username: "blue_parakeet",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg"
      },
      25: {
        id: 25,
        username: "blue_toucan",
        img_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    questionForm: ["Question body cannot be blank"],
    answerForm: ["Answer body cannot be blank"],
    topicForm: ["Description cannot be blank"]
  },
  session: {
    currentUser: {
      id: 57,
      username: "blue_hawk",
      img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
    }
  }
}
```