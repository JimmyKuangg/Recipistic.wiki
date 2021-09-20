`{`
 `entities: {`
    `users: {`
      `1: {`
       `id: 1,`
       `username: 'homechef123',`
       `email: 'homechef123@somewebsite.com'`
      `},`
      `2: {`
       `id: 2,`
       `username: 'breadmaker',`
       `email: 'sourdoughgod@gmule.com'`
      `},`
    `},`
    `recipes: {`
      `1: {`
       `id: 1,`
       `title: 'Pho Dac Biet',`
       `body: 'A noodle dish from Vietnam, consisting of piping hot beef bone broth and flat rice noodles',`
       `servings: 5,`
       `user_id: 1,`
      `},`
      `2: {`
       `id: 2,`
       `title: 'Spaghetti Aglio E Olio',`
       `body: 'Translated simply as spaghetti with garlic and oil, this simple garlic rich pasta dish will be sure to impress anyone.',`
       `servings: 2,`
       `user_id: 2,`
      `},`
    `},`
    `ingredients: {`
      `1: {`
       `id: 1,`
       `item: 'Beef Bone',`
       `description: '3 beef knuckle bones',`
       `recipe_id: 1,`
      `},`
      `2: {`
       `id: 2,`
       `item: 'Onion',`
       `description: '2 whole large onions',`
       `recipe_id: 1,`
      `},`
      `...`
    `},`
    `steps: {`
      `1: {`
       `id: 1,`
       `description: 'Blanch the bones in a pot of boiling water',`
       `recipe_id: 1`
      `},`
      `2: {`
       `id: 2,`
       `description: 'After the bones have been boiled for 30 minutes, drain the water from the bones'`
       `recipe_id: 1`
      `},`
      `...`
    `}, `
    `ratings: {`
      `1: {`
       `id: 1,`
       `rating: 5,`
       `user_id: 2,`
       `recipe_id: 1,`
      `},`
      `2: {`
       `id: 2,`
       `rating: 4,`
       `user_id: 1,`
       `recipe_id: 2,`
      `}`
    `},`
    `comments: {`
      `1: {`
       `id: 1,`
       `body: 'A delicious recipe that warms the body up quickly!',`
       `user_id: 2,`
       `recipe_id: 1,`
      `},`
      `2: {`
       `id: 2,`
       `body: 'Tasty, but too heavy on the garlic...',`
       `user_id: 1,`
       `recipe_id: 2,`
      `},`
    `},`
  `}, `
 `session: { currentUserId: 1 },`
 `ui: {`
  `modal: true/false,`
 `},`
 `errors: {`
  `login: "Invalid username / password",`
  `recipes: ["Title can't be blank", "Body can't be blank"],`
  `...`
 `}`
`}`
   