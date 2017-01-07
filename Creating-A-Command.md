Creating a Command.

Handlers/MessageHandler

simply create a public String method, name it whatever you want.

then add the annotation as follows

```Java
@CommandAnnotation(
   name = "CommandName",description = "Command Description", usage = "[Command Usage]",
   type = Constants.TYPE, channel = Constants.CHANNEL,perms = {Permissions.PERMISSION},
   requiresArgs = true, doAdminLogging = true, doResponseGeneral = true)
public String methodName(){
  // code goes here
  return String;
}
```

This will automatically add the command to everything.