Meta's Device Access Toolkit (DAT) lets a phone app other than Meta's use the glasses. The app opens a link of its own to the glasses, with a key of its own. On the glasses a Meta-signed broker app, the DWA, does the work for it. This page describes the services that carry a DAT session.

> [!NOTE]
> Nothing on this page has been tried from a phone other than Meta's. The services follow their message tables; see [Open questions](#open-questions).

## The app's link

An app's link authenticates on svc79 with the app's own EC key, the way the owner's link does. The glasses accept the key when the owner's constellation manifest lists it, and the link then has the App scope. The owner's own link does not have that scope.

## svc7009: the session

svc7009 `remote_session_service` starts, pauses, resumes and stops a session. The glasses' system serves it on both models.

`SessionStartRequest`:

| Field | Name | Value |
|---|---|---|
| 1 | app_id | The app's package name |
| 2 | session_id | Chosen by the app |
| 3 | session_name | |
| 4 | is_dev_mode | True for an app in developer mode |
| 5 | uses_dam | True |
| 6 | dwa_package_name | `com.dat.app_` and the app's Meta app id. Left out in developer mode |
| 7 | platform | 2, Android |
| 8 | sdk_version | |

Rules:

- The glasses admit only a link with the App scope.
- The glasses check that they are worn. They check nothing else about the app.
- The glasses start the DWA only when MobileConfig `wearables_dat.enable_dwa` is on and `uses_dam` is set.
- A successful answer names the DWA's version.
- During a session, an experimental message on svc7009 forwards Neural Band and touchpad gestures to the app.

## svc6500: the capabilities

svc6500 `dwa` carries every capability. Only the DWA serves it: no service of the glasses' system does.

| Type | Message | Fields |
|---|---|---|
| 1 | DwaRequest | 1 header {1 protocol version 1, 2 message id, 3 capability, 4 timestamp}, 2 body {1 query, 2 add capability, 3 remove capability, 4 capability payload}, 3 fragment |
| 2 | DwaApiResponse | The capability's answer in field 12 |
| 3 | DwaEvent | The capability's event in field 6, a heartbeat in field 7 |

A payload over 15000 bytes goes in fragments. Each capability is added, then used, then removed.

| Capability | Number |
|---|---|
| Display | 1 |
| Stream | 2 |
| Capture | 3 |
| Speech | 4 |
| IMU | 5 |
| Input | 6 |

### Display

A layout is Bloks minified JSON, gzipped: `{"layout":{"bloks_payload":{"tree":...,"ft":{}}}}`. It goes in `DisplayRequest` field 4, inside `DisplayRequestPayload` field 3 (display content). A layout replaces the whole screen.

A node is `{chr(style): {chr(key): value}}`. Its children are under key 32, its id under 33, its style under 132 and its extensions under 133.

| Component | Style |
|---|---|
| Flexbox | 13320 |
| Text | 13335 |
| Image | 13323 |
| Base style | 24201 |
| Container | 22655 |
| StaticContainer | 17256 |
| ContainerMaterial | 23457 |
| Button | 24996 |
| ButtonGroup | 24998 |
| VideoPlayer | 25506 |
| OnClickExtension | 23426 |
| RenderLifecycleExtensionV2 | 16529 |

- **Text** uses the font `optimistic-iris-hd-700` at 40 or 48 sp for headings and `optimistic-iris-sd-400` at 28 or 36 sp for body text, in `#FFFFFF` or `#CFD3D9`. A button is 88 dp tall.
- **An image** is a string under key 41: an `https://` URL, a `data:image/jpeg;base64,...` or `data:image/png;base64,...` URI of at most 600 pixels a side, or an icon as `drawable://<name>_filled_32` or `drawable://<name>_outline_32`.
- **A video** is a URL, in `DisplayRequestPayload` field 4 (video view). Field 7 stops it.
- **A click target** gets an id and the script `(jl9 "<id>")`, under key 45 on a Flexbox or key 65 on a Button. A click comes back as a DwaEvent: `DisplayEventPayload {1 DisplayEvent {1 ClickEvent {1 identifier}}}`.

`DisplayRequestPayload` also has a protobuf view tree beside the Bloks bytes, and start and stop messages with fade or slide transitions.

### IMU

`MotionStartRequest {1 rate}`, where 1 to 6 mean 5, 10, 15, 24, 30 or 60 samples a second. Events are `ImuDataEvent {repeated MotionSample}`:

| Field | Value |
|---|---|
| 1 | Timestamp, nanoseconds |
| 2 | Accelerometer, three floats, m/s^2 |
| 3 | Gyroscope, three floats, rad/s |
| 4 | Magnetometer, three floats, microtesla |
| 5 | Orientation, a quaternion x, y, z, w |
| 6 | Source: the glasses or the Neural Band |

### Speech

`SpeechStartRequest {}` has no fields. The answer names the locale. Then each event carries the text, whether it is final, and a confidence. No audio reaches the phone.

### Input

`InputStartRequest {1 sources, 2 consume back}`. Events are navigation, select, back, the action button, a capture-button press and a Neural Band drag with x, y, dx and dy.

### Stream and capture

The stream capability starts and stops the camera. The video and the audio themselves come on svc51350, as in the [Live stream](Live-stream). A photo is a capture request. The photo arrives over [airship](Airship-file-transfer) and svc18.

## Consent

The owner's phone stores each app's consent in RLDrive database `ecosystem_permissions`, as objects of type `permission_manifest`. The key is `<package>_android.permission.<NAME>`. The fields are `app_package`, `permission` and `user_consent`: NEVER, ALWAYS, ONCE or NA. The names are CAMERA, MICROPHONE, DISPLAY, IMU, ASR, INPUTS and VOICE_INVOCATION. See [Settings-and-RLDrive](Settings-and-RLDrive).

## The other services

- svc6501 `dat_app_tools` registers an app's tools and carries their calls. The glasses' system serves it.
- svc6502 `dwa_remote_config` is served by the phone.
- svc6503 and svc6504 are in the phone's service table only.

## Open questions

- Whether the glasses give the App scope to a key in a manifest that a phone other than Meta's made.
- Whether an app's link can run beside the owner's link.
- Which sensors back the IMU capability, and where speech is recognised.
- The svc7009 message types beyond the start request, and the session's errors.
- The svc6501 message table.
- The protobuf view tree beside the Bloks bytes.
