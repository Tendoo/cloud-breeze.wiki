The CanAccess method (and guard) help you to prevent unauthorized access to certain ui of a crud instance. Usually it consist of a post request send by the application to the server with the following form data : 

```json
{
   "type": "'crud.create' or 'crud.edit'",
   "namespace": "[specific namespace of the crud]",
   "id": "[optional id of the resource being edited]"
}
```
The server can response in 2 differents ways.

### AsyncResponse
An AsyncResponse is a common response send by the server. It consist of an JSON object with the following shape : 

```json
{
   "status": "failed, success, info, danger",
   "message": "[message send by the server]"
}
```