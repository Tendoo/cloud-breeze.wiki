The CanAccess method (and guard) help you to prevent unauthorized access to certain ui of a crud instance. Usually it consists of a `POST` request send by the application to the server with the following form data : 

```json
{
   "type": "'crud.create' or 'crud.edit'",
   "namespace": "[specific namespace of the crud]",
   "id": "[optional id of the resource being edited]"
}
```
The server can response in 2 differents ways.

### AsyncResponse
An AsyncResponse is a common response send by the server. It consists of an JSON object with the following shape : 

```json
{
   "status": "failed, success, info, danger",
   "message": "[message send by the server]"
}
```

If the response match the following shape, the application will open a Snackbar notification and display the response. However the response could be different.

### RedirectException
A RedirectionException is a response which makes the application proceed to a redirection. This redirection could be 
within the same application or outside. in both cases, Tendoo CMS detect the protocol used an proceed to the redirection, after having opened a snackbar notification with the server response.

A RedirectException response usually looks like this : 

```json
{
   "status": "failed, success, info, danger",
   "message" : "[message send by the server]",
   "redirectTo": "[url or relative path for the redirection]"
}
``` 