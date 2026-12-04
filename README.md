# expo-agent-foundry

[![skills.sh](https://skills.sh/b/jvegax/expo-agent-foundry)](https://www.skills.sh/jvegax/expo-agent-foundry/expo-agent-foundry)

An agent skill that tells your coding agent **where every file goes** in the `src/` of a scalable Expo app (Expo SDK 58, Expo Router), what it is called, which folder may import which, and how to prove it with a zero-dependency checker.

It covers structure only: no linter, formatter, visual design or animation opinions, and no styling library lock-in (StyleSheet, NativeWind, Uniwind, Unistyles, Tamagui and others all fit the same tree).

Reference implementation: [jvegax/expo-native-starter](https://github.com/jvegax/expo-native-starter).

```bash
npx skills add jvegax/expo-agent-foundry
```

## Your `src/` at a glance

Five trees for code, three for wiring. `screens/`, `components/` and `features/` are split the same way, **domain → entity**, so you find "where members are invited" by reading folder names. Every file below exists in the reference starter (`club` and `auth` are the example domains), except `config/sdks/analytics.ts`, which shows where an SDK initializer goes. The starter styles with `StyleSheet`; with another engine the tree is the same, and only what is inside `*.styles.ts` and `shared/theme/` changes.

```
src/
├── app/                                      ROUTES ONLY: every file is a URL, none holds logic
│   ├── _layout.tsx                           bootstrap() + <AppProviders> + <RootNavigator/>
│   ├── +not-found.tsx                        export { NotFoundScreen as default } from '@/screens/…'
│   ├── (auth)/                               signed-out group (a group never changes the URL)
│   │   ├── _layout.tsx                       → @/screens/navigation/auth/auth-stack-layout
│   │   ├── sign-in.tsx                       → @/screens/auth/session/sign-in-screen
│   │   └── sign-up.tsx                       → @/screens/auth/session/sign-up-screen
│   └── (app)/                                signed-in group
│       ├── _layout.tsx                       → @/screens/navigation/app/app-stack-layout
│       ├── details/[id].tsx                  full-screen route pushed over the tabs
│       ├── sheet.tsx                         presentation: 'formSheet' (set in the stack layout)
│       └── (drawer)/(tabs)/                  drawer → native tabs, each tab is its own Stack
│           ├── _layout.tsx                   → @/screens/navigation/tabs/app-tabs-layout
│           └── clubs/
│               ├── _layout.tsx               → @/screens/navigation/section/section-stack-layout
│               ├── index.tsx                 → @/screens/club/club/club-list-screen
│               └── [clubId].tsx              reads the param, renders <ClubDetailScreen clubId />
│
├── screens/                                  COMPOSITION: <domain>/<entity>/<name>-screen.tsx
│   ├── club/
│   │   └── club/
│   │       ├── club-list-screen.tsx          useClubsQuery() + <List> of <ClubCard>
│   │       ├── club-detail-screen.tsx        <ClubCard> + <ClubMembersSection clubId />
│   │       └── club-screens.styles.ts        layout styles of this entity's screens
│   ├── auth/
│   │   └── session/
│   │       ├── sign-in-screen.tsx            useSignInMutation() + form
│   │       ├── sign-up-screen.tsx
│   │       └── auth-screens.styles.ts
│   └── navigation/                           NAVIGATOR LAYOUTS that need app state
│       ├── root/root-navigator.tsx           the only auth decision: <Stack.Protected guard>
│       ├── app/app-stack-layout.tsx          signed-in Stack: modal and sheet options
│       ├── tabs/app-tabs-layout.tsx          NativeTabs + translated labels
│       ├── drawer/
│       │   ├── app-drawer-layout.tsx         <Drawer> + declared screens
│       │   └── app-drawer-content.tsx        custom drawer content (a view)
│       └── section/
│           ├── section-stack-layout.tsx      per-tab Stack + header options
│           └── header-menu-button.tsx        header button opening the drawer
│
├── components/                               DOMAIN UI: <domain>/<entity>/<component>/
│   └── club/
│       ├── club/
│       │   └── club-card/                    one folder per component, no index.ts
│       │       ├── club-card.tsx             export function ClubCard + type ClubCardProps
│       │       ├── club-card-header.tsx      child block, imported only from this folder
│       │       └── club-card.styles.ts       export const createStyles = (theme) => …
│       └── member/
│           ├── member-row/
│           │   ├── member-row.tsx            receives a Member, emits onPress(member)
│           │   └── member-row.styles.ts
│           ├── invite-member-button/
│           │   └── invite-member-button.tsx  calls useInviteMemberMutation()
│           └── club-members-section/
│               ├── club-members-section.tsx  SECTION: owns useMembersQuery(clubId)
│               └── club-members-section.styles.ts
│
├── features/                                 DATA + DOMAIN LOGIC, no views: <domain>/<layer>/<entity>/
│   ├── club/
│   │   ├── types/
│   │   │   ├── club/
│   │   │   │   ├── club.types.ts             ClubDto (wire) · Club (app) · UpdateClubInput
│   │   │   │   └── club.mappers.ts           toClub(dto) · toUpdateClubBody(input)
│   │   │   └── member/
│   │   │       ├── member.types.ts
│   │   │       └── member.mappers.ts
│   │   ├── api/                              one file = one endpoint = one async function
│   │   │   ├── club/
│   │   │   │   ├── get-clubs.api.ts          getClubs(params, signal) → http.get + toClub
│   │   │   │   ├── get-club.api.ts
│   │   │   │   └── update-club.api.ts
│   │   │   └── member/
│   │   │       ├── get-members.api.ts
│   │   │       └── invite-member.api.ts
│   │   ├── queries/
│   │   │   ├── club/
│   │   │   │   ├── club.keys.ts              clubKeys.all · lists() · list(params) · detail(id)
│   │   │   │   ├── get-clubs.query.ts        clubsQueryOptions() + useClubsQuery()
│   │   │   │   └── get-club.query.ts         clubQueryOptions(id) + useClubQuery(id)
│   │   │   └── member/
│   │   │       ├── member.keys.ts
│   │   │       ├── get-members.query.ts
│   │   │       └── prefetch-club-members.query.ts
│   │   ├── mutations/
│   │   │   ├── club/
│   │   │   │   └── update-club.mutation.ts   useUpdateClubMutation(): setQueryData + invalidate
│   │   │   └── member/
│   │   │       └── invite-member.mutation.ts
│   │   ├── store/  hooks/  utils/            created on demand, same <entity>/ split
│   │   └── i18n/
│   │       ├── en.json                       the "club" namespace
│   │       ├── es.json
│   │       └── resources.ts                  registered once in @/config/i18n/resources
│   └── auth/
│       ├── store/
│       │   └── session/
│       │       ├── session.store.ts          useSessionStore + selectIsSignedIn · selectToken
│       │       └── session.storage.ts        reads/writes the session via shared/lib/storage
│       ├── hooks/
│       │   └── session/
│       │       └── use-confirm-sign-out.ts   domain logic, no fetching
│       └── utils/
│           └── session/
│               └── mock-auth.ts              mock behind the api/ seam until the backend exists
│
├── shared/                                   DOMAIN-FREE: knows nothing about the app
│   ├── ui/                                   design system + UI library wrappers
│   │   ├── button/
│   │   │   ├── button.tsx
│   │   │   └── button.styles.ts
│   │   ├── text/text.tsx
│   │   ├── list/list.tsx                     the only import of @legendapp/list
│   │   ├── image/image.tsx                   the only import of expo-image
│   │   ├── icon/icon.tsx                     the only import of expo-symbols
│   │   ├── text-field/text-field.tsx         the only TextInput
│   │   ├── async-state/async-state.tsx       the one loading / error / empty view
│   │   └── form-scroll-screen/               platform files: Metro picks .android.tsx
│   │       ├── form-scroll-screen.tsx
│   │       └── form-scroll-screen.android.tsx
│   ├── lib/                                  service wrappers: one door per library
│   │   ├── http/
│   │   │   ├── client.ts                     http.get/post/…: the only fetch() in the app
│   │   │   ├── errors.ts                     HttpError (network · http · parse)
│   │   │   └── http.types.ts
│   │   └── storage/
│   │       └── storage.ts                    MMKV + SecureStore behind get / set / remove
│   ├── theme/
│   │   ├── tokens/                           colors · spacing · radii · typography · …
│   │   ├── themes.ts                         light / dark built from tokens
│   │   ├── use-theme.ts
│   │   └── use-styles.ts                     StyleSheet engine: one style object per theme
│   ├── hooks/                                use-debounced-value.ts · use-uncontrolled-form.ts
│   ├── utils/                                format.ts · invariant.ts · pagination.ts
│   ├── types/                                api.types.ts (Paginated<T>) · common.types.ts (Id)
│   ├── constants/storage-keys.ts             every storage key + SECRET_KEYS
│   └── i18n/                                 en.json · es.json · resources.ts ("common" namespace)
│
├── config/                                   COMPOSITION ROOT: wired once, at startup
│   ├── env.ts                                the only reader of expoConfig.extra, schema-validated
│   ├── app.ts                                constants that never change per environment
│   ├── bootstrap.ts                          critical SDKs → http → auth → queries → deferred SDKs
│   ├── http.ts                               configureHttp({ baseUrl, getToken, onUnauthorized })
│   ├── auth.ts                               on sign-out: clear the query cache and its persisted copy
│   ├── query-client.ts                       the single QueryClient and its defaults
│   ├── query-managers.ts                     AppState / network → focusManager / onlineManager
│   ├── query-persister.ts
│   ├── i18n/
│   │   ├── i18n.ts                           the i18next instance
│   │   ├── languages.ts
│   │   └── resources.ts                      registry of every namespace (typed keys)
│   └── sdks/
│       ├── initialize-sdks.ts                registry: critical (before 1st frame) / deferred
│       └── analytics.ts                      one initializer per SDK: initAnalytics()
│
├── providers/                                REACT TREE WRAPPERS: one provider per file
│   ├── app-providers.tsx                     the only place the stack is composed
│   ├── query-provider.tsx
│   ├── theme-provider.tsx
│   ├── keyboard-provider.tsx
│   └── keyboard-provider.android.tsx
│
└── types/                                    AMBIENT .d.ts ONLY
    ├── env.d.ts
    ├── i18next.d.ts                          typed translation keys
    └── tanstack-query.d.ts                   module augmentation (error type)
```

### How one request travels

```
club-detail-screen.tsx           useClubQuery(clubId)
 └─ get-club.query.ts            clubQueryOptions(id) → queryKey: clubKeys.detail(id)
     └─ get-club.api.ts          getClub(id, signal)
         ├─ http.get<ClubDto>    shared/lib/http/client.ts, the only fetch() in the app
         └─ toClub(dto)          club.mappers.ts: the DTO stops here, views only see Club
```

### Who may import whom

Dependencies point one way. A forbidden import means the code is in the wrong folder, never that the rule should bend.

```mermaid
flowchart LR
  app["app/<br/>routes"] --> screens["screens/<br/>composition"]
  screens --> components["components/<br/>domain UI"]
  screens --> features
  components --> features["features/<br/>data + logic"]
  features --> shared["shared/<br/>domain-free"]
  app --> providers["providers/"]
  providers --> config["config/<br/>composition root"]
  config -. "i18n + stores only" .-> features
  config --> shared
```

Components never import another domain's components, and a feature reads another feature only through its `types/` and `store/`. The full table is in [`boundaries/SUBSKILL.md`](skills/expo-agent-foundry/boundaries/SUBSKILL.md).

### "I need to add…" → where it goes

| I need… | File |
| --- | --- |
| A new URL | `app/<group>/<name>.tsx`: a one-line re-export of a screen |
| A screen | `screens/<domain>/<entity>/<name>-screen.tsx` |
| A navigator that reads app state (auth gate, tabs) | `screens/navigation/<navigator>/<name>-layout.tsx` |
| A component for one domain | `components/<domain>/<entity>/<name>/<name>.tsx` (+ `.styles.ts`) |
| A component any domain can use | `shared/ui/<name>/<name>.tsx` |
| An endpoint | `features/<domain>/api/<entity>/<verb>-<entity>.api.ts` |
| Read server data | `features/<domain>/queries/<entity>/get-<x>.query.ts` + `<entity>.keys.ts` |
| Write server data | `features/<domain>/mutations/<entity>/<verb>-<entity>.mutation.ts` |
| Wire and app types | `features/<domain>/types/<entity>/<entity>.types.ts` + `.mappers.ts` |
| Client state shared across screens | `features/<domain>/store/<entity>/<entity>.store.ts` |
| A domain hook with no fetching | `features/<domain>/hooks/<entity>/use-<name>.ts` |
| Copy | `features/<domain>/i18n/{en,es}.json` |
| A UI library (list, image, sheet) | its one wrapper in `shared/ui/<name>/` |
| A service library (analytics, payments) | its one wrapper in `shared/lib/<name>/<name>.ts` |
| An SDK `init()` | `config/sdks/<sdk>.ts`, registered as critical or deferred |
| An env var | `app.config.ts` → `extra` → validated in `config/env.ts` |
| A React provider | `providers/<name>-provider.tsx`, composed in `app-providers.tsx` |
| Fake data for mocks, tests and stories | `features/<domain>/utils/<entity>/<entity>.fixtures.ts` |
| A story (only with Storybook) | `<name>.stories.tsx` next to the component or screen |
| A color, spacing or font value | a token in `shared/theme/tokens/` (or the `@theme` in `shared/theme/global.css` with a CSS-first engine) |
| A different look or behavior on web | `Platform.select` in the `.styles.ts`, or a `<name>.web.tsx` twin next to the component |

## ⚠️ No barrel files: this one is not cosmetic

A **barrel** is any file whose job is to re-export other modules: an `index.ts` with `export * from './button'`, or a `ui.ts` with `export { Button } from '@/shared/ui/button/button'`. The skill forbids them everywhere except `src/app` routes, and the checker fails the build on them.

```ts
// ❌ one name imported, the whole design system enters this file's dependency graph
import { Button } from '@/shared/ui';

// ✅ one name imported, one module loaded; the path says exactly what this file depends on
import { Button } from '@/shared/ui/button/button';
```

On the web, a bundler's tree shaking hides much of the cost of a barrel. In React Native and Expo it does not, and you pay in the native app:

- **Bigger native bundles.** Metro bundles every module reachable from the import graph, and a barrel makes everything it re-exports reachable. Expo's [tree shaking](https://docs.expo.dev/guides/tree-shaking/) is opt-in, production-only and conservative: it cannot drop a module whose top-level code may have side effects, and in an app that is almost every module (`StyleSheet.create`, `createMMKV`, a Zustand `create()`, an SDK registration). The unused code ships inside the Hermes bytecode bundle of your `.ipa` / `.aab`.
- **Slower startup.** With the default CommonJS transform, `export { X } from '…'` compiles to an eager `require()`. Importing one `Button` through the barrel evaluates every module behind it (list, image, icon wrappers and their native libraries), and every `_layout.tsx` is evaluated at startup.
- **Require cycles.** `shared/ui/index.ts` → `card.tsx` → `@/shared/ui` (for `Text`) is a cycle. Metro warns `Require cycle:` and, depending on evaluation order, a value is `undefined` when a module first runs: a crash that appears only in some import orders.
- **Slower dev loop.** An edit invalidates every module that depends on the barrel, so Fast Refresh re-evaluates far more than the file you touched, and cycles force full reloads.
- **Hidden dependencies.** `@/shared/ui` does not say which component a file uses, and import-boundary checks cannot see through it. `@/shared/ui/button/button` does, and they can.

| Forbidden | Allowed |
| --- | --- |
| `index.ts` / `index.tsx` anywhere outside `src/app` | `src/app/**/index.tsx`: an Expo Router route, not a barrel |
| `export * from '…'` and `export * as ns from '…'`, anywhere | |
| `export { X } from '@/…'` (or a relative path) outside `src/app` | A route re-exporting its screen: `export { ClubListScreen as default } from '@/screens/club/club/club-list-screen'` |
| | A wrapper re-exporting a library type its callers need: `export type { ImageProps } from 'expo-image'` |

Libraries with a barrel entry point (lodash, some icon packs) are imported in exactly one wrapper, by subpath when the package offers one, so the cost is paid once and is visible.

**Validate it**, locally and in CI:

```bash
node <skill-dir>/validation/scripts/check-arch.mjs --only no-barrel     # index files, export *, re-exports (multi-line too)
find src -name 'index.ts*' -not -path 'src/app/*'                       # expect no output
grep -rnE "export \* (as \w+ )?from" src                                # expect no output
grep -rnE "export (type )?\{[^}]*\} from '(@/|\.)" src --exclude-dir=app # expect no output
```

## Design patterns, and where they live

The architecture is a handful of well-known patterns, each with one home. When you know the pattern, you know the folder.

### Creational: how things are built

| Pattern | Where | What it buys |
| --- | --- | --- |
| **Factory** | `queries/<entity>/<entity>.keys.ts` (`clubKeys.detail(id)`), `<x>QueryOptions()`, `createStyles(theme)` in `*.styles.ts`, `utils/<entity>/<entity>.fixtures.ts` (`buildClub(overrides)`) | Query keys, query options, style sheets and fake data are built in one place, never assembled by hand |
| **Singleton** (module instance) | `config/query-client.ts`, `shared/lib/http/client.ts`, `shared/lib/storage/storage.ts`, the i18n instance, each `*.store.ts` | One cache, one http client, one store per concern; the ES module cache guarantees a single instance |
| **Lazy initialization** | `config/sdks/initialize-sdks.ts` (deferred SDKs run on `requestIdleCallback`), secrets read once per session in `storage.ts` | Only crash reporting runs before the first frame; everything else waits |

### Structural: how pieces fit together

| Pattern | Where | What it buys |
| --- | --- | --- |
| **Facade** | `shared/lib/http/client.ts` (fetch + base URL + token + JSON + typed `HttpError` behind `http.get`), `shared/lib/storage/storage.ts` (MMKV + SecureStore behind `get/set/remove`) | Features speak one small API; swapping the engine touches one file |
| **Adapter** | `types/<entity>/<entity>.mappers.ts` (DTO → domain), `shared/ui/list`, `image`, `icon` (library → app vocabulary), `config/query-managers.ts` (AppState / network → TanStack's focus and online managers), `shared/theme/use-theme.ts` (any styling engine → one typed theme) | API renames, library swaps, platform APIs and the styling engine stop at one file |
| **Decorator** | `providers/*-provider.tsx`, stacked once in `app-providers.tsx` | Each provider adds a capability (cache, theme, keyboard) to the whole tree without the children knowing |
| **Composite** | `club-card/club-card.tsx` + `club-card-header.tsx`; screens built from components and section components | Big views grow as a tree of small files (max 150 lines), never as one long file |
| **Flyweight** | `shared/theme/use-styles.ts` (StyleSheet engine; Unistyles and class-name engines do it internally) | One style object per (factory, theme) shared by every instance of a component |

### Behavioral: how things talk

| Pattern | Where | What it buys |
| --- | --- | --- |
| **Observer** | `config/auth.ts` subscribes to the session store and clears caches on sign-out; components subscribe to store slices through exported selectors; `<Stack.Protected>` guards follow the store | Sign-out, 401s and auth listeners all converge on one store change; nothing calls `router.replace` |
| **Command** | `mutations/<entity>/*.mutation.ts`; the analytics wrapper's event queue | A write is one object that carries the request and its cache updates; calls before an SDK is ready are queued, not lost |
| **Strategy** | `storage.ts` routes each key to the keychain or MMKV (`SECRET_KEYS`); `<name>.web.tsx` / `.android.tsx` platform twins; a mock or real body behind the same `api/` signature | Behavior changes per key, platform or backend status without touching callers |
| **Mediator** | Screens | Components emit events (`onPress(club)`) and never talk to each other or across domains; the screen decides navigation, prefetching and toasts |

### Architectural: how the app is shaped

| Pattern | Where | What it buys |
| --- | --- | --- |
| **Screaming architecture** (vertical slices) | `features/`, `components/`, `screens/` split by domain → entity | Deleting or moving a domain is a folder operation |
| **Layered architecture + dependency rule** | `app → screens → components → features → shared`, enforced by the `boundary` rule | Data code never depends on views; `shared/` never depends on the app |
| **Container / Presentational** | Screens and section components own queries; components receive props and emit events | Views are reusable and testable with plain props |
| **Composition root + dependency injection** | `config/` (`configureHttp({ getToken, onUnauthorized })`), `bootstrap.ts`, `app-providers.tsx` | `shared/lib/http` never imports auth: `config/` injects the token getter |
| **Gateway + DTO / Data Mapper** | `api/` functions are the only door to the backend; DTOs stop at the mappers | The backend's shape never leaks into screens |
| **Anti-corruption layer** | One wrapper per third-party library in `shared/ui`, `shared/lib`, `config/sdks` | A library upgrade or replacement touches one folder |
| **Registry** | `config/sdks/initialize-sdks.ts`, `config/i18n/resources.ts` | SDKs and translation namespaces are added by registering one entry |
| **Server-state cache** (stale-while-revalidate) | TanStack Query in `queries/` and `mutations/` | Server data is never copied into stores; refetch, dedupe and offline come for free |

## Styling: any engine, one architecture

The skill does not pick your styling library. It [detects the one in `package.json`](skills/expo-agent-foundry/styling/SUBSKILL.md) and keeps it. **A new project uses React Native's `StyleSheet`**, with the starter's cached `useStyles(createStyles)`, because it needs no extra dependency, no Babel or Metro plugin, and no web configuration.

Whatever the engine, the same five rules hold:

1. **One token source.** Values live in `shared/theme`, and nothing else contains a hex code or a magic number.
2. **One theme facade.** `shared/theme/use-theme.ts` gives the typed theme to icons, the navigation theme and Storybook.
3. **One `<name>.styles.ts` next to each view**, holding what the engine uses:

   | Engine | `<name>.styles.ts` holds |
   | --- | --- |
   | StyleSheet (default) | `createStyles = (theme) => StyleSheet.create({…})` |
   | Unistyles 3 | `StyleSheet.create((theme) => ({…}))` with `variants` |
   | NativeWind · Uniwind | `tv()` / `cva()` class maps (token classes only, no `bg-[#…]`) |
   | Tamagui | `styled(View, { variants })` |
   | Restyle · styled-components · Emotion | the library's component or variant definitions |
4. **Variants keyed by a `const` array**, so a new variant fails `tsc` until it is styled.
5. **The engine has few doors:** `shared/theme`, `providers/theme-provider.tsx`, `*.styles.ts` and `shared/ui`.

**Web + iOS + Android from one codebase:** a difference goes at the lowest level that can hold it:
- the same style,
- then `Platform.select` inside the `.styles.ts`,
- then a `<name>.web.tsx` twin with the same props.

A screen or component never contains a `Platform.OS` branch in its JSX. Breakpoints are tokens, read by one hook or by the engine's own responsive API.

The checker reports the detected engine and warns about a second engine, style definitions outside `.styles.ts`, raw colors and Tailwind arbitrary values.

## Storybook (optional)

Only when the project already has Storybook for React Native, or the team decides to add it, the [`storybook`](skills/expo-agent-foundry/storybook/SUBSKILL.md) sub-skill turns the tree into a browsable design system, from a token to a full screen with data:

| Level | Lives in | Story title |
| --- | --- | --- |
| Foundations | `shared/theme/tokens/` | `Foundations/Colors` |
| Atoms | `shared/ui/<name>/` (Button, Text, Icon, TextField) | `Atoms/Button` |
| Molecules | `shared/ui/<name>/` (ListRow, AsyncState) | `Molecules/ListRow` |
| Templates | `shared/ui/<name>/` (Screen, ScrollScreen) | `Templates/ScrollScreen` |
| Organisms | `components/<domain>/<entity>/<component>/` | `Organisms/Club/ClubCard` |
| Screens | `screens/<domain>/<entity>/` | `Screens/Club/ClubDetail` |

- The atomic level is a story title, never a folder, so promoting a component never changes an import.
- `club-card/club-card.stories.tsx` sits next to the component; there is one story file per component.
- Variants live inside one component (`variant`, `size`, slots), declared once as a `const` array that the type, the styles and the story controls all share.
- Full screens render with their queries seeded through the same `queryOptions` the screen uses, and with a router mock that only exists in Storybook mode.
- Entry-point swapping keeps Storybook out of `src/app` and out of the app bundle.
- The checker verifies story location, titles and coverage, but only when `.rnstorybook/` exists.

## What's inside the skill

```
skills/expo-agent-foundry/
├── SKILL.md              the map: principles, folder tree, patterns, rules on one screen, done criteria
├── structure/            domain → entity folders, naming, @/ imports, no barrels, 150-line tree rule
├── boundaries/           who may import whom, and what to do when an import is forbidden
├── routes-screens/       src/app as a thin URL map, screens, navigator layouts, where a route goes
├── components/           domain components vs shared/ui, splitting, section components, hooks
├── data-layer/           services: DTOs, mappers, api functions, query keys, queries, mutations, mocks
├── state/                server cache vs local vs stores, persistence, secrets
├── sdks-wrappers/        installing libraries and SDKs, native builds, one wrapper per library
├── config-bootstrap/     env, bootstrap order, providers, i18n namespaces
├── styling/              any styling engine: detection, tokens, theme facade, variants, web + native
├── storybook/            OPTIONAL: atomic levels, stories, variants, full-screen stories, design → atoms
└── validation/           checker script, grep recipes, worked examples, CI, review checklist
    └── scripts/check-arch.mjs
```

The agent loads `SKILL.md` first and opens only the sub-skill the task needs.

## Check a project

```bash
node .agents/skills/expo-agent-foundry/validation/scripts/check-arch.mjs   # or wherever the skill was installed
```

```
check-arch: 167 files in src/ (styling: stylesheet), 0 error(s), 0 warning(s) - architecture OK
```

Node 18+, no dependencies. It checks boundaries, barrels, relative imports, naming and layer suffixes, entity folders, thin routes, the 150-line rule, wrapped libraries, direct `fetch()`, env access, the styling engine (one engine, styles in `.styles.ts`, no raw colors) and, when the project uses Storybook, story location, titles and coverage. See [`validation/SUBSKILL.md`](skills/expo-agent-foundry/validation/SUBSKILL.md) for every rule, `agent-foundry.config.json` options and CI setup.

## License

MIT
