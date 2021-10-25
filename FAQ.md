# Frequently Asked Questions

#### [List view should/shouldn't be showing up](https://github.com/tomansley/SimpliListViews/wiki/FAQ#list-view-shouldshouldnt-be-showing-up)
#### [Object not showing up in object list](https://github.com/tomansley/SimpliListViews/wiki/FAQ#object-not-showing-up-in-object-list-1)
#### [Where are all the videos showing the capabilities of Simpli List Views?](https://github.com/tomansley/SimpliListViews/wiki/FAQ#where-are-all-the-videos-showing-the-capabilities-of-simpli-list-views-1)
#### [Why is there not a lot of documentation for the app?](https://github.com/tomansley/SimpliListViews/wiki/FAQ#why-is-there-not-a-lot-of-documentation-for-the-app-1)
#### [What should I do if I find an issue?](https://github.com/tomansley/SimpliListViews/wiki/FAQ#what-should-i-do-if-i-find-an-issue-1)

<br/>
<br/>

## List view should/shouldn't be showing up
List view access is based on a number of different Salesforce settings. They are checked in the following precedence and if any one of them is TRUE the list view is displayed -

1. Does current user profile have "Modify All Data" permissions?
2. Does the current user OWN the list view?
3. Is the current user in one of the GROUPS allowed by the list view?
4. Is the current user in one of the ROLES allowed by the list view?
5. Is the current user in one of the ROLES OR SUBORDINATES allowed by the list view?
6. Is the current user in one of the TERRITORIES allowed by the list view? (to be implemented still)

See the below image showing the fields which permissions get verified against on the list view. This data is pulled in from the core list view information.

![Security Fields On List View Record](https://github.com/tomansley/SimpliListViews/blob/master/.github/Wiki/FAQ/Images/security-fields.png)

NOTE - if security on the core list view is changed then Simpli List View data must be refreshed for that list view.

## Object not showing up in object list
1. Have the list views been refreshed? If any core setting changes, including security, the list view must be refreshed.
2. Does the object have core list views? If not then the object name will not be displayed.

## Where are all the videos showing the capabilities of Simpli List Views?
They can all be found on the appexchange page which is here - [Simpli List Views AppExchange Page](https://appexchange.salesforce.com/appxListingDetail?listingId=a0N3A00000FZ7BDUA1). Scroll to the bottom section called "Customization Guides".

## Why is there not a lot of documentation for the app?
Since the app is built by one person the decision was made to create videos instead of documentation. Documentation takes a lot of time to create and once created needs to be constantly revised. This would take away from adding new features! The only documentation currently created for the project is this FAQ page and the start page on the app which contains valuable information regarding configuration options and actions and adding extension actions.

Note that there is a developer example tab which provides dev examples as well as descriptions of those examples and how to code for them.

![Developer Examples Tab](https://github.com/tomansley/SimpliListViews/blob/master/.github/Wiki/FAQ/Images/dev-examples.png)


## What should I do if I find an issue?
Report it [here](https://github.com/tomansley/SimpliListViews/issues) on github.