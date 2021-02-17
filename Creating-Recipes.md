# Create your own recipe

Keep the following items in mind. There is currently no tool or clean way to export a batch of config files that make up a recipe. You will need to pick out the necessary config files and bundle them together manually. One option for making this a little easier is to follow this process.

1) Export your current config files and commit them to a github repo
2) Make the configuration changes to your Backdrop CMS site that you wish to include in the recipe
3) Export the files to the same github repo you established in step #1 and create a diff file to see which files are new and which ones have changed.

Any files that have changed will be problematic, because our current process for importing recipes does not allow for updating existing config. Ideally, your recipe will consist entirely of new config files. 

**Do not use existing fields for views.**

At this time, config recipes should NOT include existing fields (or any config files that already exist). Our current tool "Config Batch Import" does not support the import of config files that already exist. 

Do not use the existing Body field for config recipes. You should make your own new and unique field to use instead of the default body field. 

