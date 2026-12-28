# Quality and security

These requirements apply to every feature.

## Accessibility

- The target is WCAG 2.2 level AA.
- A status always has an icon and text. Colour alone never carries meaning.
- Every drag-and-drop action has a button alternative.
- The whole application works from the keyboard.

## Appearance and languages

- Light and dark themes are available, and contrast is checked in both.
- The interface is available in Polish, English and German, with no hard-coded text.
- Layouts are checked in German, because its words tend to be the longest.
- The interface is clear and calm, and comfortable to use on a phone.

## Performance

- The interface reacts within 200 ms.
- A list of 10,000 devices filters and scrolls smoothly, using server-side paging.

## Security

The reference is OWASP ASVS 5.0, level 1.

- Automated tests try to read and change another organisation's data and to exceed the
  permissions of a role.
- Sign-in and registration attempts are rate limited.
- The application has CSRF protection and security headers.
- Two-factor authentication is optional for users. See [ADR 0004](../adr/0004-sign-in-and-sessions.md).
- Import enforces size limits and protects against ZIP bombs and spreadsheet formulas.
- Secrets are kept outside the repositories.
- Continuous integration scans dependencies, secrets and licences.

### Security headers

Every answer of the application carries them, including errors.

| Header | What it does |
| --- | --- |
| `Content-Security-Policy` | Allows scripts, styles, images and requests only from the application's own address. Blocks inline scripts and styles, and showing the application in a frame |
| `Strict-Transport-Security` | Makes browsers use only HTTPS for a year. Sent when the public address uses HTTPS |
| `X-Content-Type-Options` | Stops browsers from guessing file types |
| `Referrer-Policy` | Does not tell other websites which page a visitor came from |
| `Permissions-Policy` | Turns off the camera, microphone and location. A feature that needs one changes this |
| `Cross-Origin-Opener-Policy`, `Cross-Origin-Resource-Policy` | Keep other websites away from our windows and files |
| `Cache-Control: no-store` | Keeps API data out of the browser cache |

Browser tests fail if the policy blocks anything on our own pages.

## Data integrity

- Changes are recorded as history instead of overwriting earlier values.
- Records use UUIDs that the client can generate. Sending the same record twice does not
  create a duplicate, which later makes offline work possible.
