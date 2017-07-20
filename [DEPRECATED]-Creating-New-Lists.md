*Note: This functionality is no longer available since migrating to the new authority resource structure, in July 2017. This page is left here for when the feature will be reintroduced.*

Lists are created manually in console. After which, new items can be added to them from the list management page which you can get to from the user menu in the upper-right corner.

To create a new list, log in and start a console session:

    $ cd /usr/local/hydra/lakeshore/current
    $ bundle exec rails c production

Then, from the Rails console:

    > List.create(pref_label: "My New List", description: ["A list of things"])

The description field is optional, but is multivalued and therefore must be in an array, denoted with brackets. If you need to update an existing list, retrieve it and modify accordingly:

    > list = List.where(pref_label: "My List").first
    > list.pref_label = "New Label"
    > list.description = ["New description"]
    > list.save

To delete:

    > List.where(pref_label: "New Label").first.destroy

    