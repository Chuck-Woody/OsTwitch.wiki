```js
{
entities: {
  VODs: {
    1: {
      id: 1,
      user_id: 1,
      username: "lolTyler1",
      title: "Tyler 1 gets challenger in all roles",
      description: 1,
      views: 3000,
      category: LeagueofLegends,
      vodLink: [unsure about how to reference AWS]
    },
    2: {
      id: 1,
      user_id: 1,
      username: "lolTyler1",
      title: "Tyler 1 gets challenger in all roles again",
      description: 2,
      views: 3000,
      category: LeagueofLegends,
      vodLink: [unsure about how to reference AWS]
          },
        },
    3: {
      id: 3,
      user_id: 2,
      username: "Keenan",
      title: "Ostritch Bird Stream",
      description: 3,
      views: 300000,
      category: Birds,
      vodLink: [unsure about how to reference AWS]
      
    },
  },
  description: {
    1: {
      id: 1,
      user_id: 1,
      body: "The best LOL player NA does it again, watch me and tremble"
    },
    2: {
      id:2,
      user_id: 1
      body: "Getting challenger a second time was too easy, Im going to Korea"
    }
    3: {
      id:3,
      user_id: 2
      body: "A calming nature stream of birds, mainly ostritches"
    }
  }
  users: {
    1: {
      id: 1,
      user_id: 1,
      username: "lolTyler1"
    },
    2: {
      id: 1,
      user_id: 2,
      username: "Keenan"
    },
  },
  subscribers: {
    1: {
      id: 1,
      user_id: 2,
      subbed_to: 1
    },
    2: {
      id: 2,
      user_id: 1,
      subbed_to: 2
    },
  },
  followers: {
    1: {
      id: 1,
      user_id: 2,
      follow: 1
    },
    2: {
      id: 2,
      user_id: 1,
      follow: 2
    },
  },
  ui: {
    modal: true/false,
    darkMode: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    VOD_Form: ["VOD title cannot be blank"],

  },
  session: { currentUserId: 42 }
}
```