## Sample State

{

* entities: {

  * session: {

          user: {
              id: 1,
              username: 'Demo-lition',
              email: 'demo@user.io',
              lastName: 'lition',
              firstName: 'Demo',
              createdAt: '2021-04-19T17:30:02.030Z',
              updatedAt: '2021-04-19T17:30:02.030Z'
          }
      },

  * books: [

          {
              id: 1,
              title: '16 Accords of Madness, v. VI',
              description: 'A tale of a duel between Sheogorath and Hircine.',
              author: 'Anonymous',
              bookSeries: '16 Accords of Madness',
              coverPhotoUrl: 'https://goodskyrimreads.s3.us-east-2.amazonaws.com/Book06.png',
              createdAt: '2021-04-19T17:30:02.050Z',
              updatedAt: '2021-04-19T17:30:02.050Z'
          },
          {
              id: 2,
              title: '16 Accords of Madness, v. IX',
              description: 'Sheogorath and Vaermina strike a bet.',
              author: 'Anonymous',
              bookSeries: '16 Accords of Madness',
              coverPhotoUrl: 'https://goodskyrimreads.s3.us-east-2.amazonaws.com/Book06.png',
              createdAt: '2021-04-19T17:30:02.050Z',
              updatedAt: '2021-04-19T17:30:02.050Z'
          },
          {
              id: 3,
              title: '16 Accords of Madness, v. XII',
              description: 'Malacath\'s dealings with Sheogorath.',
              author: 'Anonymous',
              bookSeries: '16 Accords of Madness',
              coverPhotoUrl: 'https://goodskyrimreads.s3.us-east-2.amazonaws.com/Book06.png',
              createdAt: '2021-04-19T17:30:02.050Z',
              updatedAt: '2021-04-19T17:30:02.050Z'
          },
      ],

  * currentBook: {

          {
              id: 1,
              title: '16 Accords of Madness, v. VI',
              description: 'A tale of a duel between Sheogorath and Hircine.',
              author: 'Anonymous',
              bookSeries: '16 Accords of Madness',
              coverPhotoUrl: 'https://goodskyrimreads.s3.us-east-2.amazonaws.com/Book06.png',
              createdAt: '2021-04-19T17:30:02.050Z',
              updatedAt: '2021-04-19T17:30:02.050Z'
          },
      },

  * shelves: {

          read: [
              {
                  id: 1,
                  title: '16 Accords of Madness, v. VI',
                  description: 'A tale of a duel between Sheogorath and Hircine.',
                  author: 'Anonymous',
                  bookSeries: '16 Accords of Madness',
                  coverPhotoUrl: 'https://goodskyrimreads.s3.us-east-2.amazonaws.com/Book06.png',
                  createdAt: '2021-04-19T17:30:02.050Z',
                  updatedAt: '2021-04-19T17:30:02.050Z',
                  Read: {
                      userId: 1,
                      bookId: 1,
                      shelfName: 'read',
                      createdAt: '2021-04-19T17:30:02.064Z',
                      updatedAt: '2021-04-19T17:30:02.064Z'
                  }
              },
              {
                  id: 2,
                  title: '16 Accords of Madness, v. IX',
                  description: 'Sheogorath and Vaermina strike a bet.',
                  author: 'Anonymous',
                  bookSeries: '16 Accords of Madness',
                  coverPhotoUrl: 'https://goodskyrimreads.s3.us-east-2.amazonaws.com/Book06.png',
                  createdAt: '2021-04-19T17:30:02.050Z',
                  updatedAt: '2021-04-19T17:30:02.050Z',
                  Read: {
                      userId: 1,
                      bookId: 2,
                      shelfName: 'read',
                      createdAt: '2021-04-19T22:04:21.200Z',
                      updatedAt: '2021-04-19T22:04:21.200Z'
                  }
              },
        ],

          toRead: [
          {
              id: 6,
              title: '2920, vol 03 - First Seed\t',
              description: 'Details the disaster of the attempted Imperial invasion of Mournhold, Morrowind by Emperor Reman III.',
              author: 'Carlovac Townway',
              bookSeries: '2920',
              coverPhotoUrl: 'https://goodskyrimreads.s3.us-east-2.amazonaws.com/Book01.png',
              createdAt: '2021-04-19T17:30:02.050Z',
              updatedAt: '2021-04-19T17:30:02.050Z',
              ToRead: {
                  userId: 1,
                  bookId: 6,
                  shelfName: 'to-read',
                  createdAt: '2021-04-19T22:05:53.788Z',
                  updatedAt: '2021-04-19T22:05:53.788Z'
              }
          },
          {
              id: 12,
              title: '2920, vol 09 - Hearth Fire',
              description: 'Details Empress Tavia\'s agony and her suicide, Potentate Versidue Shaie convincing the emperor to sentence Rijja to death and Turala and Cassyr meeting a witch of the Skeffington Coven.',
              author: 'Carlovac Townway',
              bookSeries: '2920',
              coverPhotoUrl: 'https://goodskyrimreads.s3.us-east-2.amazonaws.com/SpellTomeConjuration.png',
              createdAt: '2021-04-19T17:30:02.050Z',
              updatedAt: '2021-04-19T17:30:02.050Z',
              ToRead: {
                  userId: 1,
                  bookId: 12,
                  shelfName: 'to-read',
                  createdAt: '2021-04-19T22:10:00.146Z',
                  updatedAt: '2021-04-19T22:10:00.146Z'
              }
          }
        ],

          currRead: [
          {
              id: 5,
              title: '2920, vol 02 - Sun\'s Dawn',
              description: 'Details one of Sotha Sil\'s lessons, Turala\'s exile and Molag Bal arriving to Gilverdale, as well as Almalexia discovering the city\'s destruction.',
              author: 'Carlovac Townway',
              bookSeries: '2920',
              coverPhotoUrl: 'https://goodskyrimreads.s3.us-east-2.amazonaws.com/IllusionSkillBook.png',
              createdAt: '2021-04-19T17:30:02.050Z',
              updatedAt: '2021-04-19T17:30:02.050Z',
              CurrRead: {
                  userId: 1,
                  bookId: 5,
                  shelfName: 'curr-read',
                  createdAt: '2021-04-19T22:03:00.331Z',
                  updatedAt: '2021-04-19T22:03:00.331Z'
              }
          },
          {
                  id: 7,
                  title: '2920, vol 04 - Rain\'s Hand',
                  description: 'Follows Sotha Sil and his initiates in their negotiation and dealings with Daedra after the destruction of Gilverdale by Molag Bal.',
                  author: 'Carlovac Townway',
                  bookSeries: '2920',
                  coverPhotoUrl: 'https://goodskyrimreads.s3.us-east-2.amazonaws.com/RestorationSkillBook.png',
                  createdAt: '2021-04-19T17:30:02.050Z',
                  updatedAt: '2021-04-19T17:30:02.050Z',
                  CurrRead: {
                      userId: 1,
                      bookId: 7,
                      shelfName: 'curr-read',
                      createdAt: '2021-04-19T22:09:34.048Z',
                      updatedAt: '2021-04-19T22:09:34.048Z'
                  }
          }
        ]
     }

  }

}