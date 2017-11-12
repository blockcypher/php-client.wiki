Now as we are able to [[ make first call | Making-First-Call]], [[ add configuration | Adding-Configurations ]], and found different ways to [[ add data | Passing-Data ]] to object, this page explains if we could add configurations differently. 

In BlockCypher SDK, you can also create a .ini configuration file, and use it to pass configurations to our SDK. 

## Instructions

First, create a file called `third.php` in your project root directory. You could alternatively copy the completed file here: [[ third.php | https://gist.github.com/josecelano/ed71ee7a4c3b156bd99c ]] and [sdk_config.ini](https://gist.github.com/josecelano/69e5b998c6c328b125f1)

1. Autoload the SDK Package. This will include all the files and classes to your autoloader. Please note, If your downloaded our SDK using composer, replace `php-client` with `vendor`. This applies for all sample code in our SDK.

    ```php
    // 1. Autoload the SDK Package. This will include all the files and classes to your autoloader
    //require __DIR__  . '/php-client/autoload.php'; // Direct Download
    require __DIR__  . '/vendor/autoload.php'; // Using Composer
    ```
2. Now, instead of creating an instance of $apiContext we did while [creating first call](Making-First-Call), we will define a constant `BC_CONFIG_PATH` pointing to the directory where we will create `sdk_config.ini`. Replace __DIR__ with another location as desired.

    ```php
    // 2. Define BC_CONFIG_PATH directory
    if(!defined("BC_CONFIG_PATH")) {
        define("BC_CONFIG_PATH", __DIR__);
    }
    ```

3. We will repeat [ step 3 and 4 ](Making-First-Call#instructions) as before to create a webhook object and make create call.
    ```php
    // After Step 2
    $webHook = new \BlockCypher\Api\WebHook();
    $webHook->setUrl("https://requestb.in/slmm49sl?uniqid=" . uniqid());
    $webHook->setEvent('unconfirmed-tx');
    ```

4. Make a Create Call and Print the WebHook
    ```php
    // After Step 3
    try {
        $webHook->create($apiContext);
        echo $webHook;
    }
    catch (\BlockCypher\Exception\BlockCypherConnectionException $ex) {
        echo $ex;
    }
    ```

5. Just before executing the script, we need to create [`sdk_config.ini`](https://gist.github.com/josecelano/69e5b998c6c328b125f1). Please [download the file](https://gist.github.com/josecelano/69e5b998c6c328b125f1) in your project root directory.

6. Run `php -f third.php` from command line. This will successfully create a webhook. The output would look similar to this:
    ```sh
    > php -f third.php
    {
        "url": "https://requestb.in/slmm49sl?uniqid=554790ee32b4d",
        "event": "unconfirmed-tx",
        "id": "34784394-bbaa-4303-bd3c-b5773e7d6ca8",
        "token": "c0afcccdde5081d6429de37d16166ead",
        "callback_errors": 0,
        "filter": "event=unconfirmed-tx"
    }
    ```

Basically, we substituted apiContext object, with `sdk_config.ini`. This allows you to provide your configurations by file based .ini file. The most important benefit to this is it eliminates the need to crete an apiContext object, and pass it on for each call. You can also use `ApiContext::setDefault(...)` if you do not want to use the .ini file.

##### TROUBLESHOOTING

````sh
PHP Fatal error:  Uncaught exception 'BlockCypher\Exception\BlockCypherInvalidCr
edentialException' with message 'Credential not found for  default user. Please
make sure your configuration/APIContext has credential information'
````

Make sure your sdk_conif.ini file contains these lines:
````ini
[Account]
acct1.AccessToken = c0afcccdde5081d6429de37d16166ead
````

`AccessToken` is case sensitive.

## Next Step

* [[Go live and profit| Going Live]]
