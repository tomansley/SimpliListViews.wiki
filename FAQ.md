# Frequently Asked Questions

## Object not showing up in object list
1. fd
2. fdfd

## List view should/shouldn't be showing up
List view access is based on a number of different Salesforce settings. They are checked in the following precedence and if any one of them is TRUE the list view is displayed -

1. Does current user profile have "Modify All Data" permissions?
2. Does the current user OWN the list view?
3. Is the current user in one of the GROUPS allowed by the list view?
4. Is the current user in one of the ROLES allowed by the list view?
5. Is the current user in one of the ROLES OR SUBORDINATES allowed by the list view?
6. Is the current user in one of the TERRITORIES allowed by the list view? (to be implemented still)

See the below image which shows the fields which permissions get verified against on the list view. This data is pulled in from the core list view information.

![Security Fields On List View Record](https://github.com/tomansley/SimpliListViews/blob/master/.github/Wiki/FAQ/Images/security-fields.png)

NOTE - if security on the core list view is changed then Simpli List View data must be refreshed for that list view.