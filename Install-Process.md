To install KMP in a production environment you need to do the following:


1. Copy the solution to a deployment location
2 Compile css and javascript using the NPM command `npm run prod`. -- If you can not do this on your host, do this before deploying your solution
3. Update the app_local.php and .env files with your environment's details
4. Update .htaccess files to make sure forwarding and URL rewriting is handling your solutions location properly (only really required if running in a subdirectory)
5. run `composer install -n` from your app's root directlry
6. run `bin/cake resetDatabase`
7. run `bin/cake updateDatabase`

If you wish to install dev seed data also run 

8. `bin/cake migrations seed --seed DevLoad`

