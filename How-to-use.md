Welcome to the wp-check-updates wiki!

This plugin is intended as a quick way to survey all the Wordpress versions, themes and versions, plugins and versions on your Wordpress estate. This can be useful for checking thing such as whether you've used a plugin which has had a security vulnerability flagged, or whether you're using out of date versions of anything, or whether a commercial theme has an update available.

For it to work it assumes that your sites are grouped together on a test or development server for easy scanning.

## To install

1. Clone the repository into a folder named wp-check-updates within the plugins directory of one of your sites
2. Edit the wp-check-updates.php file at line 29, to reflect the path to your sites e.g.

`public $path_to_sites = 'C:/wamp64/www/wordpress_sites/';`

3. Login to the wp-admin of the site where you have installed it
4. Under the Settings menu item, click the Check for Updates tab
5. When you are ready, run the checker

That's it! Please understand that the checker can take some time to run if you have many Wordpress sites to scan, each call to the API to check a version takes time to return a value, it goes as fast as it can. If you do find that it takes to long to run for your environment and you get an error such as:

`Fatal error: Maximum execution time of 180 seconds exceeded`

Edit your php.ini item max_execution_time to whatever value you require.