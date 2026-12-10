# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

## 0.26.2 (2026-12-10)

### Added

- GitHub Actions workflow that runs lint, spelling, unit tests and build on every pull request.

### Changed

- `setUserLocation` and the `location.update` viewer action now share the `LocationUpdatePayload` type instead of an untyped payload. Same fields as before.
- Development Node version bumped from 20 to 22 LTS (`.tool-versions`). Node 20 reached end of life on 2026-04-30. Supported runtimes for consumers (`engines`) are unchanged.

### Security

- Bumped transitive dependencies flagged by Trivy: `cross-spawn` to 6.0.10 / 7.1.2 (CVE-2026-137199, CVE-2026-137197, CVE-2026-137198) and `follow-redirects` to 1.16.3 (CVE-2026-111755, CVE-2026-111756, CVE-2026-116689).

## 0.26.1 (2026-12-10)

### Added

- Typed the `Organization` interface to include feature flag information.
- Typed the `Building` interface to include the organization id.

### Fixed

- Fixed camel case formatting to correctly handle `SCREAMING_SNAKE_CASE` naming conventions.

## 0.26.0 (2026-08-18)

### Added

- New `autoRenewSession` configuration flag: when enabled, the SDK renews the session before the JWT expires instead of waiting for a request to fail. Disabled by default, since it keeps a pending timer alive.
- New `onAuthSessionChange` configuration callback, invoked with the new access and refresh tokens every time the session is replaced.
- New `getValidJwt()` method, which authenticates or renews the session as needed before resolving. Prefer it over `jwt` when the token is going to be sent somewhere.
- New `dispose()` method to cancel any pending renewal when the client is no longer used.
- `auth.jwt` configurations now accept an optional `refreshToken`, so a session handed over by the host can renew itself.

### Changed

- The expiration margin is now proportional to the token lifetime, capped at 500 seconds. A fixed margin made tokens shorter than that be considered expired the moment they were issued.
- Sessions built from a JWT are now renewed too, instead of being used until they expired.
- Concurrent callers now share a single authentication request, on the first authentication as well as on a renewal. Requests issued before the first token arrived used to authenticate one by one.
- `jwt` no longer triggers a background authentication as a side effect; it just returns the token currently held. Use `getValidJwt()` for the previous behaviour.

## 0.25.1 (2026-07-21)

### Fixed

- Allow 'clipboard-write' and 'web-share' on iframe to avoid errors on chrome based browsers when trying to use 'copy url' features.

## 0.25.0 (2026-06-10)

### Added

- Add new method `viewer.cancelDirections` to cancel the computed static route and exit the directions UI.

## 0.24.0 (2026-06-09)

### Added

- Add new method `viewer.resetSession` to reset the Map Viewer session.

## 0.23.0 (2026-06-05)

### Added

- Add new event `map.clicked` to notify when the user clicks on the map.

## 0.22.1 (2026-06-04)

### Added

- allow POI IDs to be strings on select_poi api

## 0.22.0 (2026-05-21)

### Added

- Support flight IDs, external IDs and Situm IDs for both origin or destination parameters of the `viewer.startDirections` function.
- New `viewer.selectFlightById` function to select a flight given its ID.

## 0.21.0 (2026-05-20)

### Added

- Add new event `app.ready_for_auth` to notify when the Map Viewer is ready for authentication.
  - Add optional `viewerUrl` parameter to `sdk.viewer.create()` to override the default Map Viewer base URL (`https://maps.situm.com`).

## 0.20.0 (2026-05-05)

### Added

- Add new method `Viewer.startDirectionsByExternalId` to start directions using external identifiers.

## 0.19.0 (2026-04-17)

### Added

- Add new method `Viewer.selectPoiByExternalId` to select a POI given its external identifier.
- Add new method `Viewer.selectPoiCategoryByExternalId` to select a POI category given its external identifier.

## 0.18.0 (2026-03-25)

### Added

- Added new viewer methods to the `Viewer` instance: `startNavigation`, `startNavigationToCar`, `cancelNavigation`, `updateLocationStatus`, `setInitialConfig`, `setLanguage`, `setFavoritePois`, `setSearchFilter`, `showUserSettings`, `toggleUserSettings`, `updateFontSize`.
- Removed deprecated Viewer actions and events.
- Updated README.md to include documentation for the `Viewer` instance

## 0.17.2 (2026-03-04)

### Removed

- Removed deprecated navigation computation library related types

## 0.17.1 (2026-03-02)

### Fixed

- Updated parameter typing for the `viewer.openLocationPicker` function

## 0.17.0 (2026-02-13)

### Added

- Add new method `openLocationPicker` to open Location Picker mode.

  Location Picker mode hides the default map UI and places a draggable marker on the map, either at a given position or replacing an existing POI.

```ts
// Place the marker replacing an existing POI
viewer.openLocationPicker({
  poiIdentifier: 12345,
});

// Open on a specific location
viewer.openLocationPicker({
  initialPosition: {
    latitude: 42.86345,
    longitude: -8.54359,
    floorIdentifier: 12345,
  },
});
```

- Add new event `ui.location_picker_dragged` with the updated marker position when the marker is moved.

```ts
viewer.on("ui.location_picker_dragged", (event) => {
  console.log(event.coordinate);
});
```

## 0.16.0 (2026-02-03)

### Added

- Add new parameters to `select_poi` and `select_poi_category` actions to allow [selecting POIs and categories by external identifier](https://developers.situm.com/pages/rest/openapi/beta.html#/External%20Point%20of%20Interest%20Categories).

## 0.15.0 (2026-01-08)

### Added

- Add new methods to manage GeoJSON and GeoJSONTheme.

  Upload a GeoJSON:

  ```ts
  await situmSDK.cartography.uploadGeoJSON({
    buildingId: 1234,
    geojson: myGeoJSON,
  });
  ```

  Delete a GeoJSON:

  ```ts
  await situmSDK.cartography.deleteGeoJSON(buildingId);
  ```

  Upload a GeoJSON theme:

  ```ts
  await situmSDK.cartography.uploadGeoJSONTheme({
    buildingId: 1234,
    theme: myGeoJSONTheme,
  });
  ```

## 0.14.0 (2025-12-11)

### Added

- Add new method to center camera in the Map Viewer component.

  ```ts
  viewer.setCamera({
    zoom: 10,
    bearing: 0,
    pitch: 0,
    transitionDuration: 1000,
    center: { latitude: 42.863450025098274, longitude: -8.54359901596718 },
  });
  ```

## 0.13.0 (2025-12-11)

### Added

- Add new method to set the UI mode of the viewer.

  ```ts
  viewer.setUiMode({ mode: "explore" });
  ```

- Add new method to calculate static routes between two points.

  ```ts
  viewer.startDirections({
    navigationFrom: 1,
    navigationTo: 2,
    routeType: "CHOOSE_SHORTEST",
  });
  ```

## 0.12.3 (2025-12-09)

### Fixed

- Fixed incorrect export of `SitumApiPermissionLevel` enum.

## 0.12.2 (2025-12-01)

### Changed

- Export `SitumApiPermissionLevel`, `BuildingListElement`, `PoiCategory`, `PoiCreateForm`, `PoiUpdateForm`, `CustomField` and `Organization` types

## 0.12.1 (2025-11-25)

### Fixed

- Fixed incorrect parameter typing in public methods `selectPoiCategory`, `deselectPoiCategory`, `selectFloor`, `selectCar`, `setFollowUser` and `cleanTrajectory`.

### Changed

- Improved MapViewer event and action typings for better developer experience and stricter type validation.

## 0.12.0 (2025-11-14)

### Added

- Add new method to deselect poi categories.

  ```ts
  viewer.deselectPoiCategory();
  ```

### Fixed

- Fixed Typescript types not being exported correctly.

### Internal

- Code analysis using Trivy.

## 0.11.0 (2025-11-05)

### Added

- Implement all the actions wrappers that are supported by the map viewer

  ```ts
  viewer.selectFloor(xx);
  viewer.selectPoiCategory(xx);
  viewer.setFollowUser();

  // among others
  ```

- Implement all the events that are supported by the map viewer

  ```ts
  viewer.on(ViewerEventType.XX);
  ```

## 0.10.0 (2025-10-02)

### Added

- Add new Viewer domain to ease integration of map viewer using JS.
  - New API allows to render a map with indoor features and
    control it via JS apis.
  - Allow to show multiple viewers on the same web page.
  - Allow to show realtime users using Situm REST API on top of the
    map viewer
  - Allows to show user trajectories reports using Situm REST API
    on top of the map viewer, among others.
  - Added event subscribing for map is ready, poi selected, building selected
    floor selected
- Add new reports domain that allows to fetch information from the
  Situm REST API /api/v1/reports

### Improved

- Bump JS dependencies
- Replace eslint and prettier with biome

## Segurity

- Upgrade axios dependency to fix CVE CVE-2025-58754

## 0.9.3 (2025-07-03)

### Changed

- Define authSession as asynchronous

### Added

- Added new method to retrieve jwt

## 0.9.2 (2025-06-06)

### Fixed

- Added categoryIds to PoiCreateForm and PoiUpdateForm.

## 0.9.1 (2025-04-09)

### Internal

- Bump JS dependencies.

## 0.9.0 (2025-04-09)

### Added

- New `uploadImage` method for uploading images to Situm services

## 0.8.10 (2025-02-19)

### Fixed

- Fixed typo in path link types

## 0.8.9 (2025-02-17)

- Rename getApiKeys to getPositioningApiKeys, and limit api key
  fetchingto positioning privileges

## 0.8.8 (2025-02-10)

- Republish version due to error

## 0.8.7 (2025-02-10)

### Fixed

- Internal Improvements

## 0.8.6 (2025-02-10)

### Added

- New function to fetch user's positioning and read-only apikeys

### Fixed

- Typos fixing

## 0.8.5 (2024-11-12)

### Added

- Added icon and selectedIcon as optional props to PoiUpdateForm

## 0.8.4 (2024-10-18)

### Improved

- Improve build process to export types so third-party can use them
- Improve GeofenceForm.geometric type

## 0.8.3 (2024-09-17)

### Fixed

- Fix typo in SitumApiPermissionLevel typing enum

## 0.8.2 (2024-09-11)

### Added

- Move all the auth session logic to its own domain, this allows third
  integrators to query for session information, specifically permission access level
- Lazy load all internal domain (cartography, auth, realtime, user). This
  improves code maintability.

### Improved

- Improved documentation

## 0.8.1 (2024-07-19)

### Fixed

- Fix build problem

## 0.8.0 (2024-07-18)

### Added

- Implement new auth mechanism by direct pass of a JWT string
- Add method to renew expired JWT

### Improvements

- Migrate all tests to raw jest expectations, removed chai and mocha
- Improve all JSDoc comments
- Updated almost all dependencies to latest versions (important to fix a CVE from axios)

### Fixed

- Fix createPoi and patchPoi methods broken due to invalid types

## 0.7.1 (2024-04-24)

### Fixed

- Fixed error on pois fetching duplicating pois when there were outdoor pois,

## 0.7.0 (2023-11-03)

### Fixed

- Query params where not passed propertly

### Added

- Add new compact view support for the buildings and pois endpoints. This new view allow to save bandwidth while fetching information.

## 0.6.1 (2023-08-18)

### Improvements

- Remove the email parameter in email/apikey authentication. Now you only need to specify a valid apikey.

## 0.5.0 (2023-05-26)

### Added

- Added cartesian coordinates to Poi instances.

## 0.4.0 (2023-03-30)

### Added

- SDKConfiguration may include an optional _lang_ parameter to override the _Accept-Language_ HTTP header. Fallsback to "en" if no language is provided. This avoids known issues when retrieving translated entities (bad translations due to sending arbitrary Accept-Language headers).

  Usage example:

```js
const SitumSDK = require("@situm/sdk-js");

const situmSDK = new SitumSDK({
  auth: {
    apiKey: "MY-API-KEY",
    email: "MY-EMAIL",
  },
  domain: "https://dashboard.situm.com",
  lang: "es",
});
```

Technically you could use any [standard Accept-Language values](https://www.rfc-editor.org/rfc/rfc9110.html#name-accept-encoding) but we recommend to stick to [ISO_639-1](https://en.wikipedia.org/wiki/ISO_639-1), avoiding language variants. For example, don't use "es-GB", use "es" instead.

## 0.3.0 (2022-11-02)

### Added

- Handler for fetching the current organization info (activated modules, logos, accent colors)

### Improvements

- Add base domain to the poi categories icon urls. This fixes image urls pointing to wrong environment.

## 0.2.0 (2022-04-22)

## Fixed

- build: Export types propertly to dist/index.d.ts

## 0.1.0 (2022-04-12)

### Improvements

- **BREAKING CHANGES!**
  - renamed method `realtime.getUserPositions` to `realtime.getPositions`
  - renamed method `getFloorsOfBuildingId` to `getFloors`
  - renamed method `updatePath` to `patchPath`
  - renamed method `getPoisOfBuiding` to `getPois, now supports filtering`
  - renamed method `searchGeofences` to `getGeofences`
- build:
  - move to rollup and esbuild as the build system
  - generate cjs, umd and es5 builds
- chore: improve typing system by using generics in the base API
- test:
  - Improve test coverage
- doc:
  - Added documentation for all domain methods
  - Improved typedoc configuration to export symbols of internal
    domain classes. Now you can use `npm run doc` to generate documentation in docs/public

### Fixed

- ensure to pass base configuration in the SitumSDK main class
- remove duplicated User-Agent headers check in apiBase
- crash in browsers due to user-agent header not writeable
- Disable injecting version in headers for now
- double check in content-type header while building request headers

## 0.0.5 (2022-02-21)

### Improvements

- Separated all data mappers (functions to map server responses to TS objects)
  into the adapters/ folder
- Added JSDoc to all API wrappers
- Renamed `getFloorsOfBuilding` to `getFloorsByBuildingId`
- Renamed `searchGeofences` to `getGeofences`

### Fixed

- Crash in cartography fetch request due to improper server response handling

## 0.0.4 (2022-02-14) 💌 edition

### Added

- API wrappers for the POI REST api, now with the complete CRUD

### Fixed

- ES 2017 support

## 0.0.1 (2021-12-30)

This is the first version of the Situm Javascript SDK.Please bear in mind this is the first draft version. You must not use it as a production-ready package. We will publish further more stable versions.

### Added

- Consumer wrappers for the cartography REST API for the cartography (floors, geofences, pois, paths, events)
- Consumer wrappers for the Users REST API
- Consumer wrappers for fetching realtime positioning.
- Support for multiple authentication methods
