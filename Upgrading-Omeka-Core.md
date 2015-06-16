Couple of notes on upgrading Omeka core with our repositories:

- If using the Linked Data Elements plugin, please run a diff against its corresponding files in core to make sure other changes haven't been made.  It loads its own copies, thus disregarding the corresponding core files, so make sure any changes made to those core files by the upgrade are ported back into the plugin.

- Update the text in new application/views/scripts/collections/show.php to match the current version.  (see discussion here:  http://omeka.org/forums/topic/only-5-items-being-shown-on-collection-page-please-help )