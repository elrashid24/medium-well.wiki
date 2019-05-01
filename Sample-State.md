```js
{
  entities: {
    stories: {
      1: {
        id: 1,
        authorId: 11,
        title: "I Hate Overcooked Steak",
        body: "Well-done steak is essentially chicken",
        storyPic: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRstf_XfFBqn3hQAOG0SScgbFynAeFMFMfmcgSvvSSmEJ7Ov_VX"
        publishDate: "Feb 2, 2019"
      },
      2: {
        id: 2,
        authorId: 6,
        title: "I killed 50 men",
        body: "I was 14 when I lost my shins in WW2",
        storyPic: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQfa5ItpTrnlq74Envs7qbeXHhD7t5D83-MEaf_H56wqGyOVVzt"
        publishDate: "May 6, 2018"
      },
      3: {
         id: 3,
        author_id: 5,
        title: "First Day of Home Economics",
        body: "My dad thinks i'm taking autoshop",
        storyPic: "https://vignette.wikia.nocookie.net/kingofthehill/images/e/ea/92939.png/revision/latest?cb=20130809050425"
        publishDate: "Jan 9, 2019"
      }
    },

    comments: {
      4: {
        id: 4,
        authorId: 11,
        storyId: 9,
        body: "That's a mighty fine looking steak, I tell you what!",
        publishDate: "Feb 7, 2017"
      },
      9: {
        id: 9,
        authorId: 6,
        storyId: 12,
        body: "I lost my shins in the war!",
        publishDate: "Feb 7, 2017"
      },
      2: {
        id: 2,
        authorId: 5,
        storyId: 13,
        body: "Can I assume the potatoes will be MASHED tonight?",
        publishDate: "Feb 7, 2017"
      },


    users: {
      11: {
        id: 11,
         firstName: "Hank",
        lastName: "Hill",
        email: "HankHill@gmail.com",
        profilePic: "https://vignette.wikia.nocookie.net/youtubepoop/images/d/d9/Hank_Hill.jpg/revision/latest?cb=20100515015508"
      },
      6: {
        id: 6,
        firstName: "Cotton",
        lastName: "Hill",
        email: "ww2Hero@yahoo.com",
        profilePic: "https://statici.behindthevoiceactors.com/behindthevoiceactors/_img/chars/cotton-hill-king-of-the-hill-74.7.jpg"
      }
      5: {
        id: 5,
        firstName: "Bobby",
        lastName: "Hill",
        email: "BobbyThrill@hotmail.com",
        profilePic: "https://statici.behindthevoiceactors.com/behindthevoiceactors/_img/chars/cotton-hill-king-of-the-hill-74.7.jpg"
      }
    },
    claps: {
      10: {
        id: 10,
        clapperId: 11,
        storyId: 6,
      },
      11: {
        id:11, 
        likerId: 5,
        storyId: 6,
      },
      12: {
        id:12,
        likerId: 11,
        storyId: 5,
      },
    }
  },
  follows: {
      10: {
        id: 10,
        followerId: 11,
        followeeID: 6,
      },
      11: {
        id:11, 
        followerId: 5,
        followeeId: 6,
      },
      12: {
        id:12,
        followerId: 11,
        followeeId: 5,
      },
    }
  },
  errors: {
    login: ["Incorrect username/password combination"],
    storyForm: ["Story title cannot be blank"],
  },
  session: { currentUserId: 11 }
}
```