By default, after a successful authentication, the user is redirected to the dashboard. However, this behaviour might be changed in various ways : 
- Using a URL which point to a specific page on the application
- Using a URL which include a query param "redirect" as a link or relative path.

### Using a specific URL which point to a page
This is a regular case of authentication redirection. You might receive a link from a coworker or access from your browser history. In such situation, Cloud Breeze will attempt to sign you in. If it fails, the intented URL will be saved as a fallback redirection and you'll be redirected to the login page.

### Using a specific URL which include a redirect query param
This helps you to force the application to redirect the user after the authentication. One of the common case is, you have made a module, but want the user to be redirected to a specific page of your module (not necessarily on the Cloud Breeze Dashboard). You can then include a "redirect" query param of a URL where you want the user to be redirected back. 

The good point here is, when the user access to the auth pages (login, registration, logout), Cloud Breeze save the "redirect", so that if the user move to the redirection and comeback to login, he'll be redirected to the saved intented URL page.

Here is an example of a valid URL with a redirect query param :

`http://mywebsite.com/auth/login?redirect=http://mywebsite.com/foo/bar`
