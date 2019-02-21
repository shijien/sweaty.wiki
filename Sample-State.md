# Sample State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "John1995",
        email: "john1995@gmail.com",
        fname: "",
        lname: "",
        imgUrl: "",
        friend_ids: [],
        city: "",
        state: "",
        country: "",
        height: "",
        weight: "",
        birthday: ""
      },
      2: {
        id: 1,
        username: "John1995",
        email: "john1995@gmail.com",
        fname: "",
        lname: "",
        imgUrl: "",
        friend_ids: [],
        city: "",
        state: "",
        country: "",
        height: "",
        weight: "",
        birthday: ""
      }
    },
    
    exercises: {
      1: {
        id: 1,
        mapurl: "",
        imgurl: "",
        type: "running",
        name: "marathon practise in LA",
        location: "Los Angeles",
        distance: '23',
        duration: '300',
        userId: 1,
        done: true,
      },
      2: {
        id: 2,
        mapurl: "",
        imgurl: "",
        type: "running",
        name: "marathon practise in SF",
        location: "Los Angeles",
        distance: '26',
        duration: '200',
        userId: 2,
        done: true,
      },
    },
    comments: {
      1: {
        id: 1,
        body: "Fight on!",
        authorId: 1,
        exerciseId: 1
      },
      2: {
        id: 2,
        body: "Fight on!",
        authorId: 2,
        exerciseId: 1
      },
    },
    cheers: {
      1: {
        id: 1,
        exerciseId: 2,
        authorId: 1
      },
      2: {
        id: 2,
        exerciseId: 1,
        authorId: 2
      }
    },
  },
  goals: {
      1: {
        id: 1,
        activity: "run",
        goalType: "",
        goalTarget: "",
        startTime: '',
        endTIme: '',
        runnerId: 1,
        done: true
      },
      2: {
        id: 2,
        activity: "run",
        goalType: "",
        goalTarget: "",
        startTime: '',
        endTime: '',
        runnerId: 1,
        done: false
      },
    },
  ui: {
    loading: true,
    sorting: true, 
    pagination: true,
    screen: true
  },
  errors: {
    login: ["Incorrect username/password"],
  }
}
```