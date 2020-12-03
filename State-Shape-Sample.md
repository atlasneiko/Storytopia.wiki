```Javascript
{
  entities: {

    currUser:{
      id: 1,
      },
    users:{
      1:{
        id: 1,
        username: "John123",
        email: "johnsnow@gmail.com"
        storyIds: [1,2],
        commentIds: [1]
      },
      2:{
        id: 2,
        username: "Oliver666",
        email: "olivethegreat@gmail.com"
        storyIds: [3],
        commentIds: [2]
      }
      },
      3:{
        id: 3,
        username: "notJohn123",
        email: "johnsblack@gmail.com"
        storyIds: [],
        commentIds: [3]
      }
    },
    stories:{
      1:{
        id:1,
        userId: 1,
        title: "story 1",
        subtitle: "where everything begins",
        body:
        "One advanced diverted domestic sex repeated bringing you old. Possible procured her trifling laughter thoughts property she met way. Companions shy had solicitude favourable own. Which could saw guest man now heard but. Lasted my coming uneasy marked so should. Gravity letters it amongst herself dearest an windows by. Wooded ladies she basket season age her uneasy saw. Discourse unwilling am no described dejection incommode no listening of. Before nature his parish boy.",
        updatedAt: 12/03/20,
        commentIds:[1,2]
      },
      2:{
        id:2,
        userId: 1,
        title: "story 2",
        subtitle: "what comes after",
        body:
        "Folly words widow one downs few age every seven. If miss part by fact he park just shew. Discovered had get considered projection who favourable. Necessary up knowledge it tolerably. Unwilling departure education is be dashwoods or an. Use off agreeable law unwilling sir deficient curiosity instantly. Easy mind life fact with see has bore ten. Parish any chatty can elinor direct for former. Up as meant widow equal an share least.",
        updatedAt: 12/03/20,
        commentIds:[3]
      },
      3:{
        id:3,
        userId: 2,
        title: "story 3",
        subtitle: "the beginning of the end",
        body:
        "Another journey chamber way yet females man. Way extensive and dejection get delivered deficient sincerity gentleman age. Too end instrument possession contrasted motionless. Calling offence six joy feeling. Coming merits and was talent enough far. Sir joy northward sportsmen education. Discovery incommode earnestly no he commanded if. Put still any about manor heard.",
        updatedAt: 12/04/20,
        commentIds:[]
      }
    },
    comments:{
      1:{
        id:1,
        body: "I am a comment!",
        userId: 1,
        storyId: 1
      },
      2:{
        id:2,
        body: "I am a comment, too!",
        userId: 2,
        storyId: 1
      },
      3:{
        id:3,
        body: "Hello world!",
        userId: 3,
        storyId: 2
      }
    }

  },
  ui: {
    modal: true / false,
    loading: true / false,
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
  },
  session:{
    currentUserId: 3
  }
}
```
