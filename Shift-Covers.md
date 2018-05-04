The shift covers system is undoubtedly the most complicated part of Sidekick. Here's why:
- It does real-time synchronization with Google Calendars
- There are 8 different ways someone can post or take a shift cover
- It has to work across Daylight Savings Time
- It has to not inadvertently create shifts during holidays or other times when there aren't supposed to be shifts

## On a high level, the system works as follows:
1. Collect the info needed to process the shift cover
1. Validate all the data to make sure it's not going to break things
1. Figure out how many new calendar events will need to be made and all the details for those events
1. Create the new event(s) on the Google calendar
1. Delete the old events on the Google cal
1. Notify all the right people about the shift cover
1. Trigger the synchronizer to make the changes on the google calendar apply to our database as well
1. Return to the user and tell them that the shift cover has succeeded! 

Here's the process for each of the 8 possible shift covers:

### Post single full shift:
- Probably the most common shift cover

To be continued...



