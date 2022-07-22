## Welcome to the MeetUs wiki!

MeetUs is a clone of Meetup.

## DB Schema Design

![drawSQL-export-2022-07-22_12_10](https://user-images.githubusercontent.com/44452044/180506666-b2bfde48-cf73-498c-a262-3166076ee200.png)

## Features

### Log In
* Users can sign up, log in, and log out
* Users must log in to use certain features

### Groups
* Create a group.
* Update a group.
* Get a list of all groups.
* Delete a group if you're the group organiser.

### Membership
* Request membership to a group
* Update the status of a user's membership
* Get a list of the members in a group
* Remove a member

## Redux State Shape
```
store = {
    session: {},
    events: {
        eventId: {
            eventData,
            groupId: "groupType string", //this is categoryId in the db schema image
            user: {user who is hosting event},
            venue: {
                venueData
            }
        optionalOrderedList: []
        },
    rsvps: {
        rsvpId: {
            rsvpData,
            user: {userData},
            event: {eventData}
        },
        optionalOrderedList: []
        },
    groups: {
        normalizedGroupData,
        users: {normalizedUserData},
        events: {normalizedEventData},
        optionalOrderedList: []
        }
}
```