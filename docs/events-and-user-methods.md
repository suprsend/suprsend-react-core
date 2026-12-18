# Events and User methods

### Prerequisites

- Integrate [SuprSendProvider](../README.md#integration) in your application.

### Call track and user update methods

```typescript
import { useSuprSendClient } from '@suprsend/react-core';

const suprSendClient = useSuprSendClient(); // get the client

suprSendClient.track('TEST_EVENT'); // trigger event
suprSendClient.user.addEmail('noone@example.com'); // user method
```

Detailed documentation of events and user methods is available [here](https://docs.suprsend.com/docs/js-events-and-user-methods).

### Set user location

`suprSendClient.user.setLocation` sends the user's current location to SuprSend. The location is recorded against the active tenant (the `tenantId` passed to [SuprSendProvider](../README.md#integration)), or against the `default` tenant if none is set.

```typescript
import { useEffect } from 'react';
import { useAuthenticateUser, useSuprSendClient } from '@suprsend/react-core';

function LocationTracker() {
  const suprSendClient = useSuprSendClient();
  const { authenticatedUser } = useAuthenticateUser();

  useEffect(() => {
    // wait for SuprSendProvider to authenticate the user
    if (!authenticatedUser) return;

    navigator.geolocation.getCurrentPosition(async (position) => {
      const response = await suprSendClient.user.setLocation({
        lat: position.coords.latitude,
        lng: position.coords.longitude,
        accuracy_m: position.coords.accuracy,
        recorded_at: new Date(position.timestamp).toISOString(),
        permission: 'while_using',
      });

      if (response.status === 'error') {
        console.error(response.error);
      }
    });
  }, [authenticatedUser, suprSendClient]);

  return null;
}
```

Call `setLocation` only after the user is authenticated (`authenticatedUser` from [useAuthenticateUser](../README.md#check-for-authenticated-user) is set), else it returns a `VALIDATION_ERROR` response. The SDK doesn't read the location or ask for location permission itself.

`lat` (-90 to 90), `lng` (-180 to 180) and `accuracy_m` (meters, 0 or more) are required. `recorded_at` is an ISO 8601 date string and defaults to the current time. `permission` can be `always`, `while_using`, `denied`, `restricted`, `prompt` or `unknown`. Browsers report only granted, denied or prompt, so pass `while_using` when access is granted. The `LocationPayload` and `LocationPermission` types are exported from `@suprsend/react-core`. See the [web-sdk docs](https://github.com/suprsend/suprsend-web-sdk/blob/main/docs/events-and-user-methods.md#set-location) for full details.
