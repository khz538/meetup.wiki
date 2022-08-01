```
store = {
    session: {
        user: {UserData},
    },
    groups: {
        normalisedGroupData,
        optionalOrderedList: [],
        },
    events: {
        eventId: {
            normalisedEventData,
            groupId: "groupType string", //this is categoryId in the db schema image
            user: {user who is hosting event},
            venue: {
                venueData
            }
        optionalOrderedList: []
        },
    },
}
```