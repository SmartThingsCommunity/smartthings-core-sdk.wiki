The SmartThings API can be used to send **Notifications** to individual users of your SmartThings enabled device.  Notifications are a part of your Device Profile as you can see [here.](https://smartthings.developer.samsung.com/docs/devices/plugin/overview.html?highlight=Notifications)

## Functions

**Note:** The list of functions can be found [here.](https://github.com/SmartThingsCommunity/smartthings-core-sdk/blob/master/src/endpoint/notifications.ts#L83)

* **create** - Sends a push notification to mobile apps belonging to the location.  **Requires** the data for the notification request.  If the client has been configured with a location ID, it can be omitted from this request.
