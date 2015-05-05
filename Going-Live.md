In order to point your application to live payments to BlockCypher API endpoints, you need to follow two steps:

## 1. Get the live credentials
 Enabled Live Credentials for the appropriate service, by completing the process on your [dashboard -> Your App](https://accounts.blockcypher.com/dashboard) as shown below.

[[/images/live-credentials.png]]
## 2. Set your configurations
  * If using [sdk_config.ini](https://github.com/blockcypher/php-client/wiki/File-based-Configurations), add `mode = live` in the `[Service]` section (a complete example can be found [here](https://gist.github.com/josecelano/69e5b998c6c328b125f1#file-gistfile1-ini-L23)):
````ini
...
;Service Configuration
[Service]
; can be set to sandbox / live
mode = live
...
````
  * If using [code based configurations](https://github.com/blockcypher/php-client/wiki/Adding-Configurations), add `mode` as follows:
```php
$apiContext->setConfig(
      array(
        ...
        'mode' => 'live',
        ...
      )
);
``` 
## 3. Profit ...
... with BlockCypher !