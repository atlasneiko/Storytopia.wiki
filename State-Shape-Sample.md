``` Javascript 
{
  entities: {
    currUser:{
      1:{
        id: 1,
        username: '',
        email: ''
      }
    },
    stories:{
      1:{
        id:1,
        userId: 1,
        title: "",
        subtitle: "",
        body:"",
        updatedAt: datetime,
        commentIds:[]
      }
    },
    comments:{
      1:{
        id:1,
        body: "",
        userId: 1,
        storyId: 1
      }
    }

  },
  ui: {
    modal: true / false,
    loading: false / false,
    theme: "default"
  },
  errors: {
    postErr: [
      "missing title",
      "missing subtitle",
      "missing body"
    ],
    loginErr: [
      'invalid username or password'
    ]
  }
}
```