This sample project is a simple web app that you can explore to understand what each BlockCypher APIs can do for you. Irrespective of how you [[installed your SDK | Installation ]], you should be able to get the samples running by following the instructions below:

## Viewing Sample Code
You can [view sample source codes here](http://blockcypher.github.io/php-client/sample/). However, we recommend you run samples locally to get a better idea.

## Instructions

If you are running PHP 5.4 or greater, PHP provides a [[ built-in support | http://php.net/manual/en/features.commandline.webserver.php]] for hosting PHP sites.

Note: The root directory for composer based download would be `vendor` and for direct download it would be `php-client`. Please update the commands accordingly.

1. Run `php -f php-client/blockcypher/php-client/sample/index.php` from your project root directory if you installed the SDK using direct download from releases or `php -f vendor/blockcypher/php-client/sample/index.php` if you installed it using Composer.

2. This would host a PHP server at `localhost:5000`. The output should look something like this:
  
    ```
    <!-- Welcome to BlockCypher REST SDK -- >
    PHP 5.4.24 Development Server started at Tue May 05 13:44:47 2015
    Listening on http://localhost:5000
    Document root is D:\project\php-client\blockcypher\php-client\sample
    Press Ctrl-C to quit.
    ```

3. Open [http://localhost:5000/](http://localhost:5000/) in your web browser, and you should be able to see the sample dashboard.

4. You should see a sample dashboard page as shown below:
[[/images/sample_web.png]]

#### Configuration (Optional)

The sample comes pre-configured with a test account but in case you need to try them against your account, you must
   * Obtain your token from our [website](https://accounts.blockcypher.com/)
   * Update the [bootstrap.php](https://github.com/blockcypher/php-client/blob/master/sample/bootstrap.php#L32) file with your new token.

## Alternative Options

There are two other ways you could run your samples, as shown below:

* #### Alternatives: LAMP Stack (All supported PHP Versions)

    * You could host the entire project in your local web server, by using tools like [MAMP](http://www.mamp.info/en/) or [XAMPP](https://www.apachefriends.org/index.html).
    * Once done, you could easily open the samples by opening the matching URL. For e.g.:
`http://localhost/php-client/blockcypher/php-client/sample/index.html`

* #### Alternatives: Running on console
    > Please note that there are few samples that requires you to have a working local server, to receive callbacks when user creates a new webhook

    * To run samples itself on console, you need to open command prompt, and direct to samples directory.
    * Execute the sample php script by using `php -f` command as shown below:
    ```bat
    php -f chains/GetChain.php
    ```

    * The result would be as shown below:
    [[/images/sample_console.png]]

#### More Help

If you are looking for a full fledged application that uses the RESTful APIs, check out the Wallet sample app at https://github.com/blockcypher/php-wallet-sample (coming soon!)

## Next Step

* [[  Different ways to pass data | Passing-Data ]]