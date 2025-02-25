After you've made any theme updates, you need to do the following:

### A. Theme repo side:

1. Change the version in the style.css file found in the root of the utc-tailwind-genesis-theme folder on line 8.
1. Create a clean updated branch, and PR your changes to the remote repo.
1. After code review, merge to dev.
1. Merge to main.
1. Once it is merged to main, create a new release with the new number you gave in step 1. Be sure to list the changes that were made in the description.

### B. Blog repo side:

1. Go back to your local and at the root of your project, open the composer.lock file.
1. Find `"name": "utc/utc-tailwind-genesis-theme",` and change the version to the new release number.
1. PR the composer.lock file to the remote repo.
1. After code review, merge to dev.
1. Merge to main.
1. Next, at the command line: Do a `vendor/bin/envoy run deploy` to deploy the develop branch to the test site.
1. Go to twebvmin11 and  twebvmin12 servers (you’ll need to have admin permissions) and restart the PHPs by clicking the Virtual Min tab, scrolling to the bottom, opening the "Server Status" accordion, and reloading the two PHPs.
1. Check the twebblog.utc.edu to see if your changes are there.

If everything looks good. You are ready to repeat B6-B9 using production code to get the new theme updates into production.