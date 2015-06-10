## Problem

Only on homestead, you may get one of the following errors:

![](https://cldup.com/ASxIo4qX8D.png)
![](https://cldup.com/FJvJ5FVNQg.png)

## Solution

Remove the contents of the following folder `storage/framework/cache`.

Next run `php artisan asgard:install --force`.


## Reason

I can't explain this, but Homestead seems to keep the cache folder, **even on a clean install**.
