```
store = {
    session: {
        user: {
          id,
          username,
          firstName,
          lastName,
          email,
          token,
        },
    },
    groups: {
        id: {
          id,
          organizerId,
          name,
          about,
          type,
          private,
          city,
          state,
          numMembers,
          previewImage,
          Images,
          Organizer,
          Events,
          Members,
        },
        optionalOrderedList: [],
        },
    events: {
        eventId: {
            id: {
              id,
              groupId,
              venueId,
              name,
              description,
              type,
              capacity,
              startDate,
              numAttending,
              previewImage,
              Venue,
              Group,
              EventAttendees,
              Images,
            },
        optionalOrderedList: []
        },
    },
}
```