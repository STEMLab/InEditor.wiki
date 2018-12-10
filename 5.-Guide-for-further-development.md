The internal behavior of the editor basically follows the publish-subscribe method.
So if you want to add a function, you need to define a new message, write a callback function for it, and define the trigger.
The formal developing steps for this are as follows.

1. Define new message.<br>
You must define the message by referring to MessageSpec.<br>
A previously defined message is recorded in [here](https://1drv.ms/x/s!Al6Rfm8fSHhmixYuTC9Vh_PI84Ch).<br>
It is recommended that new messages be recorded in the [shared document](https://1drv.ms/x/s!Al6Rfm8fSHhmixYuTC9Vh_PI84Ch) for sharing the development process.
2. Create a callback function at the Subscriber that will be called when the message is published.<br>
If the message is a saveable message, create an additional callback function for UndoObj(UndoObj.undoFun, function which creates UndoObj.obj).
3. Push the function defined in 2 to the callbackFunctions of the subscriber.<br>
If the Subscriber is a `Manager` type, use `addCallbackFun`.
4. Select a specific EventHandler and create a callback function which publish new message.<br>
Set new message trigger to handlerBinder using `setHandlerBinder` function.
5. If the event handler's binding function for the trigger specified in step 5 does not exist in the `EventHandler` class, add that part.<br><br>