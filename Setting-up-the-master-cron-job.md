WebEternal CMS utilizes cron jobs (scheduled tasks) to keep your website information updated. To set-up the master cron job please follow the instructions below.

Add the master cron job to cPanel
Log-in to your cPanel account
Navigate to Advanced -> Cron Jobs
Scroll down to "Add New Cron Job"
Select the common setting "Once Per Minute"
Add WebEngine's master cron path inside the "Command" field: `/usr/bin/php` -q `/home/PATH_TO_YOUR_WEBENGINE_FILES/includes/cron/cron.php >/dev/null`