All API endpoints requires a user with the "administrator" role to be authenticated.

## Authentication using the JWT Auth plugin
Authentication is supported through the [JWT Auth](https://wordpress.org/plugins/jwt-auth/) WordPress plugin.

Using this plugin, you must provide an ``Authorization``
 header on each request to the API, representing an allowed user.  
Read the plugin documentation for more details.