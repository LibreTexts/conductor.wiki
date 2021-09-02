This Roadmap lists development tasks and _planned_ changes to the Conductor platform, organized by priority. For a nightly list of changes, see the [Changelog](https://github.com/LibreTexts/conductor/blob/master/CHANGELOG.md). 

# High Priority
* **Commons**
    * Layout
        * Reduce banner image size
        * Fix default banner image issue
    * Catalog(s)
        * "Reset search" button
        * Filters layout redesign (and hide by default)
        * "Campus Bookshelves"/"Central Bookselves"/"Learning Objects" Filter
        * Ensure Campus Commons interface is ready
        * Implement campus-specific catalogs server-side
        * Enable/Disable Books on Campus Commons
    * Collections
        * Collection View in Commons
        * Collections Cover Photos (review)
        * (LibreCommons) Auto-generated collections for OER Programs (review: approved publishers)
        * (Campus Commons) Campus Collections for Educational Systems
    * Homework
        * Rename "ADAPT" to "Homework"
        * Import a local copy of ADAPT Commons and refresh nightly to limit service outage impacts
        * Individual ADAPT pages?
        * Prepare for LibreStudio listings
* **Conductor**
    * Organizations
        * Ensure Organization data is being refreshed if missing
    * Collections
        * Remove resource from Collection
        * Collection privacy: private, public, campus
    * *Authentication*
        * SSO Authentication (In Progress)
        * Registration
        * Disable SSO/Registration temporarily


# Medium Priority
* **Commons**
    * Statistics (review: disable on Campus Commons?)
    * Summary in Book View
    * Tailor Subject filter listings to the currently selected Library
    * Investigate adding Learning Objects to the Catalog

* **Conductor**
    * Mailgun integration (announcements, signup, etc.)
    * Control Panel
        * Users Manager
    * Account Settings
        * Change Password
    * Login
        * Reset Password


# Lower Priority
* Table of Contents in Book View

# To Review
* Ensure Harvest Request infrastructure is ready, then update [harvest.libretexts.org](harvest.libretexts.org)
* Ensure Adoption Report infrastructure is ready, then update [adopt.libretexts.org](adopt.libretexts.org)