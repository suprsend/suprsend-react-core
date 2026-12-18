# Changelog

## 2.6.1

### Changed

- Upgraded `@suprsend/web-sdk` dependency to `^5.6.1`, which accepts `granted` as a `permission` value in `user.setLocation()`. Pass `granted`, `denied` or `prompt`, matching what browsers report. The `LocationPermission` type includes `granted`.

[2.6.1]: https://github.com/suprsend/suprsend-react-core/compare/v2.6.0...v2.6.1

## 2.6.0

### Added

- `useSuprSendClient().user.setLocation({ lat, lng, accuracy_m, recorded_at?, permission? })` sends the user's location for the active tenant (or the `default` tenant if none is set). `recorded_at` defaults to the current time, and `permission` can be `always`, `while_using`, `denied`, `restricted`, `prompt` or `unknown`. The `LocationPayload` and `LocationPermission` types are exported. [Read more](docs/events-and-user-methods.md#set-user-location).

### Changed

- Upgraded `@suprsend/web-sdk` dependency to `^5.6.0`, which adds `user.setLocation()` ([web-sdk changelog](https://github.com/suprsend/suprsend-web-sdk/blob/main/CHANGELOG.md#560)).

[2.6.0]: https://github.com/suprsend/suprsend-react-core/compare/v2.5.0...v2.6.0

## 2.5.0

### Added

- New translation keys `archiveAll`, `archiveAllConfirm`, `archiveAllStarted` and `cancel`, available in all built-in languages.

### Changed

- Upgraded `@suprsend/web-sdk` dependency to `^5.5.0`, which adds `feedClient.markAllAsArchived()` to archive all of the user's notifications ([web-sdk changelog](https://github.com/suprsend/suprsend-web-sdk/blob/main/CHANGELOG.md#550)).

[2.5.0]: https://github.com/suprsend/suprsend-react-core/compare/v2.4.0...v2.5.0

## 2.4.0

### Added

- `SuprSendFeedProvider` now accepts a `disconnectWhenHidden` prop (defaults to `true`): disconnects the feed socket after the tab is hidden for 1 minute, and reconnects and refreshes the feed when the tab is visible again. Pass `false` to keep the socket always connected.

### Changed

- Upgraded `@suprsend/web-sdk` dependency to `^5.4.0`, which adds the `disconnectWhenHidden` option and reconnects the feed socket when the tab becomes visible if the server had closed it ([web-sdk changelog](https://github.com/suprsend/suprsend-web-sdk/blob/main/CHANGELOG.md#540)).

[2.4.0]: https://github.com/suprsend/suprsend-react-core/compare/v2.3.0...v2.4.0

## 2.3.0

### Added

- `SuprSendFeedProvider` now accepts a `reachability` prop (defaults to `false`). Opt in to know whether the feed is actually working for a user: whether the browser has internet, whether the feed socket is live and whether the client can reach the feed notifications API, combined into an `ONLINE | CONNECTING | DEGRADED | AUTH_ERROR | OFFLINE | UNKNOWN` status. Read it as react state with `useFeed().reachability`, which is `undefined` when not opted in. [Read more](docs/inbox.md#tracking-reachability).

### Changed

- Upgraded `@suprsend/web-sdk` dependency to `^5.3.0`, which adds feed reachability tracking ([web-sdk changelog](https://github.com/suprsend/suprsend-web-sdk/blob/main/CHANGELOG.md#530)).

### Notes

- Reachability is off by default so no integration changes are needed.

[2.3.0]: https://github.com/suprsend/suprsend-react-core/compare/v2.2.0...v2.3.0

## 2.2.0

### Added

- `SuprSendProvider` now accepts a `pushTokenActionOnTenantChange` prop (`'none' | 'copy' | 'move'`, defaults to `'none'`). It controls what happens to the existing webpush subscription when the `tenantId` prop changes: `copy` attaches it to the new tenant as well, `move` detaches it from the current tenant and attaches it to the new tenant. If the device has no push subscription, the tenant switch still succeeds. No changes are needed if you don't use webpush with multiple tenants.
- `SuprSendProvider` now accepts a `tenantChangeHandler` callback, invoked with the `changeTenant` response whenever a `tenantId` prop change switches the active tenant of the identified user. Use it to detect a failed switch, in which case the previous tenant stays active.

### Changed

- Upgraded `@suprsend/web-sdk` dependency to `^5.2.0`, which adds the `pushTokenAction` option to `changeTenant` ([web-sdk changelog](https://github.com/suprsend/suprsend-web-sdk/blob/main/CHANGELOG.md#520)).

[2.2.0]: https://github.com/suprsend/suprsend-react-core/compare/v2.1.0...v2.2.0

## 2.1.0

### Changed

- Upgraded `@suprsend/web-sdk` dependency to `^5.1.0`. The changes in this release come from the web-sdk, see the [web-sdk 5.1.0 changelog](https://github.com/suprsend/suprsend-web-sdk/blob/main/CHANGELOG.md#510) for details:

### Notes

- No integration changes are needed.

[2.1.0]: https://github.com/suprsend/suprsend-react-core/compare/v2.0.0...v2.1.0

## 2.0.0

### Added

- Tenant scoping support for multi-tenant workspaces. No changes are needed if your workspace doesn't use multiple tenants.
  - `SuprSendProvider` now accepts a `tenantId` prop that scopes the identified user's events, preferences and feed to that tenant. Its value must match `scope.tenant_id` in the `userToken` payload, else it raises a scoping error.
  - Changing the `tenantId` prop switches the active tenant of the identified user.
  - `tenantId` in `SuprSendFeedProvider` options takes priority over the active tenant set in `SuprSendProvider` (else the `default` tenant) and pins the feed to that tenant. Without it, the feed follows the active tenant on `SuprSendProvider` and re-initializes inbox automatically when it changes.

### Changed

- Upgraded `@suprsend/web-sdk` dependency to `^5.0.0`, which adds the underlying tenant scoping support ([web-sdk changelog](https://github.com/suprsend/suprsend-web-sdk/blob/main/CHANGELOG.md)).

### Notes

- Previously fetched preferences keep the tenant they were fetched with. Call `getPreferences` again after a tenant change to load the new tenant's data.

[2.0.0]: https://github.com/suprsend/suprsend-react-core/compare/v1.2.3...v2.0.0
