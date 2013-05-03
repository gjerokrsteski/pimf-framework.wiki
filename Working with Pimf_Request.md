You can work with Pimf_Request instance at anny class which extends the Pimf_Controller_Abstract class, or you can create it somewhere else
for at your application and retrieve the desired variables.

Creating a new instance outside of the controller.

    $request = new Pimf_Request($_GET, $_POST, $_COOKIE, $_SERVER['argv']);

Retrieves the HTTP GET variables.

    $request->fromGet()->get('name');

Retrieves theCLI arguments passed to script.

    $request->fromCli()->get('name');

Retrieves the HTTP POST variables.

    $request->fromPost()->get('name');

Retrieves the HTTP Cookies.

    $request->fromCookie()->get('name');
