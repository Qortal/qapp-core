# qapp-core

`qapp-core` is an npm library designed to simplify the development of Qortal applications (q-apps).

It provides a set of high-level helper functions and reusable components that streamline common tasks when building on QDN (Qortal Data Network):

- seamless authentication and automatic user info management

- simplified CRUD operations for interacting with QDN data

- easy tools to display and manage QDN resource lists

- a growing set of utility functions to accelerate development

## Peer dependencies

`qapp-core` does **not** bundle React, MUI or the i18n stack. Every app must install
compatible versions of the packages below, or `npm install` will fail with
`ERESOLVE`.

| Package               | Accepted range          | Why it is a peer                                                                                                                     |
| --------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `react`               | `^19.0.0`               | Hooks and component context must be the same instance as the host app.                                                               |
| `react-dom`           | `^19.1.0`               | Same React runtime.                                                                                                                  |
| `react-router-dom`    | `^7.3.0 \|\| ^7.6.2`    | `useNavigate`/`To` types are shared.                                                                                                 |
| `@mui/material`       | `^7.3.0 \|\| ^9.2.0`    | Components and theme are rendered by the host app.                                                                                   |
| `@mui/icons-material` | `^7.3.0 \|\| ^9.2.0`    | Must match the `@mui/material` major.                                                                                                |
| `@mui/system`         | `^7.3.0 \|\| ^9.2.0`    | `styled()` from [`VideoPlayer-styles.ts`](src/components/VideoPlayer/VideoPlayer-styles.ts:1). Must match the `@mui/material` major. |
| `@emotion/react`      | `^11.14.0`              | MUI's style engine.                                                                                                                  |
| `@emotion/styled`     | `^11.14.0`              | MUI's style engine.                                                                                                                  |
| `i18next`             | `^25.1.2 \|\| ^26.3.6`  | The translation runtime. Only one copy may be installed.                                                                             |
| `react-i18next`       | `^15.5.1 \|\| ^17.0.11` | Must share a single `I18nContext` with the app.                                                                                      |

### Why both majors are accepted

`qapp-core` only imports stable, long-lived MUI APIs (`Box`, `Dialog`,
`Typography`, `styled`, `useTheme`, …) and the app-facing code paths were verified
to run on both MUI 7 and MUI 9. Accepting both ranges means an app already on the
MUI 7 line is not forced to migrate. New apps should use MUI 9.

**Do not mix majors.** `@mui/material`, `@mui/icons-material` and `@mui/system`
must all resolve to the same major, otherwise `npm install` fails by design.

### i18n must be a single instance

`qapp-core` creates its own i18next instance and passes it explicitly to
`useTranslation` (see [`useLibTranslation.tsx`](src/hooks/useLibTranslation.tsx:5)),
so library translations resolve even when the host app also initialises i18next.
Even so, install only one copy of `i18next` and `react-i18next`: duplicate copies
produce two React contexts and make translations in app components unreliable.
If you see nested copies, run `npm dedupe` and check your ranges match the table
above.
