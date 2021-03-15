``` javascript
{
 entities: {
    spots: {
      1: {
        id: 1,
        description: 'beautiful spot by the lake',
        longitude: 'some numbers',
        latitude: 'some numbers',
        spot_type: 'tent',
        details: {...},
        activities: [swimming, hiking, ...],
        host_id: 1,
      },
      2: {
        id: 2,
        description: 'RV site up in the mountains',
        longitude: 'some numbers',
        latitude: 'some numbers',
        spot_type: 'RV',
        details: {...},
        activities: [hiking, skiing, ...],
        host_id: 3,
      },
      3: {
        id: 3,
        description: 'tranquil cabin in the woods',
        longitude: 'some numbers',
        latitude: 'some numbers',
        spot_type: 'cabin',
        details: {...},
        activities: [swimming, hiking, ...],
        host_id: 1,
      },
    },
    users: {
      1: {
        id: 1,
        first_name: 'John',
        last_name: 'Cigale',
        email: 'jcigale98@gmail.com',
      },
      2: {
        id: 2,
        first_name: 'Jeremiah',
        last_name: 'Goodson',
        email: 'jgood@gmail.com',
      },
      3: {
        id: 3,
        first_name: 'Tony',
        last_name: 'Gabagool',
        email: 'tgabs@gmail.com',
      },
   },
   bookings: {
      1: {
        id: 1,
        start_date: '8/20/2020', 
        end_date: '8/28/2020', 
        user_id: 2,
        spot_id: 1,
      },
      2: {
        id: 1,
        start_date: '8/12/2020',
        end_date: '8/23/2020', 
        user_id: 1,
        spot_id: 2,
      },
   },  
   reviews: {
      1: {
        id: 1,
        title: 'Dissapointed',
        body: 'No room for a tent the whole spot was a swamp',
        recommended: false,
        author_id: 2,
        spot_id: 1,
      },
      2: {
        id: 2,
        title: 'beautiful view',
        body: 'nice spot with great view',
        recommended: true,
        author_id: 1,
        spot_id: 2,
      },
   },  
 }
  ui: {
    loading: true/false,
    modal: true/false,
  },
  errors: {
    login: ["Incorrect email or password"],
    spotListing: ["Spot description can't be blank"],
  },
  session: { currentUserId: 2 }
}



```