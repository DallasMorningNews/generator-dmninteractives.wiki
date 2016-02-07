Need to restart or edit a project you or someone else already published?

Download the zip file created during the publishing step. (You can get it from the project folder in the `interactives.dallasnews.com` S3 bucket.)

Create a folder in your usual development directory and unzip the contents in it. This creates a perfect copy of the development directory at the time the project was last published.

Simply add a new `aws.json` credentials file and move to the projects root directory in your terminal to continue developing with `gulp`.

Republishing any changes with `gulp` will overwrite what was previously published.