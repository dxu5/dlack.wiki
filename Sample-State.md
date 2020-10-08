```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "derek.j.xu@gmail.com",
        username: "dxu5",
      },
      20: {
        id: 20,
        email: "yolanda@email.com",
        username: "yolandabuffs",
      },
      23: {
        id: 23,
        email: "diluc@email.com",
        username: "dilucc4rry",
      }
    },
    channels: {
      11: {
        id: 11,
        title: "Design Docs Group",
        private: false
      },
      25: {
        id: 25,
        title: "Functional Design",
        private: true
      }
    },
    messages: {
      23: {
        id: 23,
        body: 'Let's try to get this done soon!'
        authorId: 1
        channelId: 25
      },
      30:{
        id: 30,
        body: 'When is the deadline for this project?'
        authorId: 20
        channelId: 25
      }
      35: {
        id: 35,
        body: 'Wow these are some good designs!'
        authorId: 23
        channelId: 11
      }
    },
    userChannels: {
      6:{
         id: 6,
         userId: 1,
         channelId: 11
      }
      8: {
        id: 8,
        userId: 1,
        channelId: 25,
      },
      12:{
        id: 12,
        userId: 20,
        channelId: 25,
      },
      25: {
        id: 25,
        userId: 23,
        channelId: 11
      }
    },
  },
  errors: {
    session: ["Incorrect username/password combination"],
  },
  session:{
     currentUserId: 1,
  },
  ui: {
     currentChannelId: 25,
     modals: true/false
  }
}
```