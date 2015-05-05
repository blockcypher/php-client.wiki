BlockCypher-PHP-SDK allows you to configure the SDKs to your need. There are many configurations available. In this step, we will add more configurations to our `first.php` that we created when [ making the first call to BlockCypher using our SDK.](Making-First-Call)

## Instructions

First, make a copy of `first.php` and name it `second.php`. You could alternatively copy the completed file here : [[ second.php | https://gist.github.com/josecelano/b84c2d2dcb6e1f750ba8 ]]

1. Open `second.php` and locate the code that creates a new instance of $apiContext. ApiContext object is a context object that holds/relates to configurations that you want to pass to each request to BlockCypher SDK. Add the following code immediately after that.

    ```php
// Step 2.1 : Between Step 2 and Step 3
$apiContext->setConfig(
      array(
        'log.LogEnabled' => true,
        'log.FileName' => 'BlockCypher.log',
        'log.LogLevel' => 'FINE'
      )
);
    ```
2. Save and run `php -f second.php`. This will execute the same code as we saw earlier, with similar output. So, what changed ? Go to your project directory, and you will notice a new file `BlockCypher.log` has been created. It should look something like this:

    ```log
[10-01-2015 10:35:52] BlockCypher\Core\BlockCypherHttpConnection: INFO: POST https://api.blockcypher.com/v1/btc/hooks/
[10-01-2015 10:35:52] BlockCypher\Core\BlockCypherHttpConnection: FINE: Content-Type: application/json
[10-01-2015 10:35:52] BlockCypher\Core\BlockCypherHttpConnection: FINE: User-Agent: BlockCypherSDK/BlockCypher-PHP-SDK 0.16.1 (lang=PHP;v=5.5.14;bit=64;os=Darwin_14.0.0;machine=x86_64;openssl=0.9.8r;curl=7.28.1)
[10-01-2015 10:35:52] BlockCypher\Core\BlockCypherHttpConnection: FINE: Authorization: Bearer xyz123123....
[10-01-2015 10:35:52] BlockCypher\Core\BlockCypherHttpConnection: FINE: BlockCypher-Request-Id: xxxxxxxxx
[10-01-2015 10:35:52] BlockCypher\Core\BlockCypherHttpConnection: FINE: Payload : {"url":"https://requestb.in/slmm49sl?uniqid=554790ee32b4d","event":"unconfirmed-tx"}

[10-01-2015 10:35:52] BlockCypher\Core\BlockCypherHttpConnection: FINE: Response : {"url":"https://requestb.in/slmm49sl?uniqid=554790ee32b4d","event":"unconfirmed-tx","id":"34784394-bbaa-4303-bd3c-b5773e7d6ca8","token":"c0afcccdde5081d6429de37d16166ead","callback_errors":0,"filter":"event=unconfirmed-tx"}
    ```

Basically, what we did was told SDK to `enable` Logging, and write logs with `FINE` to `BlockCypher.log`. You can change those settings, and achieve desired result. 

This is one of the configuration SDK provides. There are many other configurations that would be discussed later in the documentation.

##### NOTE

* To reduce redundant code and minimize security risks, you could create a file `bootstrap.php` and move all your configuration settings there, and just `include` bootstrap.php.

## Next Step

* [[ Running Samples | Samples ]]