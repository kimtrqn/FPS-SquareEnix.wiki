```javascript
{
  entities: {
    article: {
      1: {
        id: 1,
        title: "bluebirds like blueberries",
        description: 'fdafafa,
        commentId: 11,
      },
      2: {
        id: 2,
        title: "bluebirds like blueberries",
        description: 'fdafafa,
        commentId: 11,  
   },
      3: {
        id: 3,
        title: "bluebirds like blueberries",
        description: 'fdafafa,
        commentId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        commentListIds: [1, 3],        
      },
      25: {
        id: 25,
        username: "blue_toucan",
        authoredChirpIds: [2],
      }
    },
    comment: {
      10: {
        text: 'fafdafaf
        commentUser Id: 1,
      },
      11: {
        text: 'fafdafaf
        commentUser Id: 1,
      },
      12: {
        text: 'fafdafaf
        commentUser Id: 1,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    comment: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}

```