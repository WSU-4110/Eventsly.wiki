# Date: 11/2/21
## Participants:
Greg, Racquel, Devin, Mark, CJ
## Summary:
* Discuss next features
* Review PRs
* Plan demo
* Update Git issues
* Open discussion
## Description:
* Follow up from 10/26: Bookmark limit will be implemented when the bookmarking functionality is implemented
*Greg closed FR7. Search for events. Need to implement a limit for how many events a user can make (limited
to 15 events), then Greg can also close FR8. Create Event
* Devin is checking that all 15 allowed bookmarks will fit and properly display on the Bookmarks page.
Then Devin can close FR6. View Bookmarks.
* CJ has PR open for branch `feature/loadpins`. This branch satisfies FR1. Click pins for preview,
FR11.Remove Expired Events from Map, and FR14. Load Event Pins. All active pins get retrieved from the 
database and displayed at the proper location on the map. A pop-up is also bound to each pin with their
respective event information.
## Going Forward:
* If a PR for a feature has been accepted, but all the aspects of that functional requirement were not
satisfied:
** Create a new branch named update/[feature]. e.g. update/viewbookmarks.
* Implement limit to how many events a user can create.
* Check bookmark display for 15 events - ensure no issues. 
* Remove expired events from bookmarks - update query.
* Need to add link to full event details page from bookmarks list view. - implement with Expand Pop-up feature
