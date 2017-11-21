```javascript
{  
  entities: {
    posts: {
      1: {
        id: 1,
        img_url: "url/url",
        author_id: 1,
        likes: 12,
        comments: [1, 2, 3],
        location: some location Id,
        hashtags: [1, 2, 3]
      },
      2: {
        id: 2,
        img_url: "url/url2",
        author_id: 1,
        likes: 45,
        comments: [4, 5]
      },
      3: {
        id: 3,
        img_url: "url/url3",
        author_id: 2,
        likes: 15,
        comments: [7]
      }
    },
    users: {
      1: {
        id: 1,
        username: "kodak",
        img_url: "prof_pic/url"
        followers: [2, 3, 4]
      }
      2: {
        id: 2,
        username: "canon",
        img_url: "prof_pic/url2"
        followers: [1, 3, 4]
      },
      3: {
        id: 3,
        username: "sony",
        img_url: "prof_pic/url3"
        followers: [1, 2, 4]
      }
    }
    comments: {
      1: {
        id: 1,
        body: "blah blah",
        post_id: 1,
        author: "sony" //should this be author_id?
      }
    },
    hashtags: {
      1: {
        id: 1,
        tag: "#codingisfun",
        post_id: 1,
      },
      2: {
        id: 2,
        tag: "#codingishard",
        post_id: 1,
      }
    },
    locations: {
      1: {
        id: 1,
        location: "King's Landing", //should this be GPS coordinates?
        post_id: 1,
        author: "sony"
      }
    },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Please upload a valid photo"],
  },
  session: {
    currentUser: {
      id: 5,
      username: "nikon",
      img_url: "prof_pic/url5"
    }
  }
}
```