Getting Started with JimTervals.

The aim of JimTervals is to allow you to communicate with your Intervals account and extend the functionality for your own needs/applications.  

JimTervals is a fairly simple PHP MVC framework that uses Curl to get and set information.

The first thing you need to do to get started is to allow API access in your intervals account in order to generate a token. This can be obtained by visiting https://{YOUR INTERVALS SUBDOMAIN}.intervalsonline.com/account/api/ and clicking 'generate token'.

When you get this token you will need to add this to the constant 'INTERVALS_API_KEY' located in app/config.php file:
define('INTERVALS_API_KEY', 'yourTokenGoesHere');

...