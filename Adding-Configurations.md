BlockCypher-PHP-SDK allows you to configure the SDKs to your need. There are many configurations available. In this step, we will add more configurations to our `first.php` that we created when [ making the first call to BlockCypher using our SDK.](Making-First-Call)

## Instructions

First, make a copy of `first.php` and name it `second.php`. You could alternatively copy the completed file here: [[ second.php | https://gist.github.com/josecelano/b84c2d2dcb6e1f750ba8 ]]

1. Open `second.php` and locate the code that creates a new instance of $apiContext. ApiContext object is a context object that holds/relates to configurations that you want to pass to each request to BlockCypher SDK. Add the following code immediately after that.

    ```php
// Step 2.1 : Between Step 2 and Step 3
$apiContext->setConfig(
      array(
        'mode' => 'live',
        'log.LogEnabled' => true,
        'log.FileName' => 'BlockCypher.log',
        'log.LogLevel' => 'FINE'
      )
);
    ```
2. Save and run `php -f second.php`. This will execute the same code as we saw earlier, with similar output. So, what changed ? Go to your project directory, and you will notice a new file `BlockCypher.log` has been created. It should look something like this:

    ```log
[05-05-2015 01:37:48] BlockCypher\Core\BlockCypherHttpConnection: INFO	: POST https://api.blockcypher.com/v1/btc/main/hooks?token=c0afcccdde5081d6429de37d16166ead
[05-05-2015 01:37:50] BlockCypher\Core\BlockCypherHttpConnection: INFO	: Response Status 	: 201
    ```

Basically, what we did was told SDK to `enable` Logging, and write logs with `FINE` to `BlockCypher.log`. You can change those settings, and achieve desired result. 

This is one of the configuration SDK provides. There are many other configurations that would be discussed later in the documentation.

##### NOTE

* To reduce redundant code and minimize security risks, you could create a file `bootstrap.php` and move all your configuration settings there, and just `include` bootstrap.php.

## Next Step

* [[ Running Samples | Samples ]]