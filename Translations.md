# Translations

The mobile app speaks **English** (`en`), **Gujarati** (`gu`) and **Hindi** (`hi`). The admin
console stays in English.

There is no i18n library. A small in-house module in `mobile/src/i18n/` does the whole job:
`translate.ts` is the engine, and the dictionaries are JSON files, one per namespace per language.

> Before launch, a native speaker of each language reads every Gujarati and Hindi text in the app.
> The first texts were written for everyday use, not yet checked by one.

## Using it

```jsx
import { useT, useLanguage, useLocaleTag } from '@/i18n';

function IssueCount({ count, wardName }) {
  const t = useT();                    // redraws when the language changes
  const language = useLanguage();      // 'en' | 'gu' | 'hi', for @civic/domain labels
  const localeTag = useLocaleTag();    // 'en-IN' | 'gu-IN' | 'hi-IN', for dates
  return <Text>{t('citizen.home.issueCount', { count, ward: wardName })}</Text>;
}
```

| Need | Use |
|---|---|
| Text in a component | `const t = useT();` then `t('namespace.group.key', params)` |
| Text outside a component (a toast in a `catch`) | `import { t } from '@/i18n'`; it reads the language at call time, so never store its result in a module-level constant |
| Issue type, status, priority, role | `getIssueTypeLabel(type, language)` and friends from `@civic/domain` |
| Dates | `formatDate`, `formatDateTime`, `formatRelativeTime` from `@civic/domain`, with `useLocaleTag()` |
| The language list | `APP_LANGUAGES` from `@civic/domain` (each name in its own script) |
| Switch language | `setLanguage('gu')`; the app redraws at once and remembers it on the device |

## Where the language comes from

1. The signed-in user's `language` from their profile.
2. Signed out: the last language chosen on the device.
3. Otherwise the device's own language, if it is one of the three.
4. Otherwise English.

Setup and edit profile switch the app the moment a language is tapped; closing the sheet without
saving switches back.

Gujarati and Hindi are drawn in the system font, because Inter has no Gujarati or Devanagari
letters. Always style text through `theme.type` and `theme.fonts`, never a hard-coded
`fontFamily`, or the weights are lost in those languages.

## Namespaces

Keys look like `<namespace>.<screen>.<what>`, and the first part is always the file.

| Namespace | What it covers |
|---|---|
| `common` | Buttons and words used everywhere, shared errors, offline banner, not-found, admin-blocked |
| `nav` | Tab labels and stack titles |
| `auth` | Sign-in, register, code entry, forgot, reset and change password, Aadhaar, setup |
| `citizen` | Home, map, announcements, notifications, rewards, leaderboard, profile, subscriptions |
| `issue` | The issue screen and its sheets, the report flow, home issue lists, SOS, the assistant |
| `worker` | Every worker screen and the task screen |
| `components` | Shared components that belong to no single screen |

Files live at `mobile/src/i18n/locales/{en,gu,hi}/<namespace>.json`.

## Parameters and plurals

- Parameters are `{name}` in the text and `{ name: value }` in the call. Every language must use
  the same parameters, placed wherever its grammar wants them. Never build a sentence by joining
  translated pieces; word order differs.
- Plurals: pass `count` and write the key twice, with `_one` and `_other`:

  ```json
  "issueCount_one": "{count} issue",
  "issueCount_other": "{count} issues"
  ```

  `_one` is used when `count` is 1 and `_other` otherwise, in all three languages.
- Numbers stay as Western digits. Proper nouns, place names and the brand "Civic Seva" are kept
  as they are. Gujarati and Hindi use the polite form.
- A missing key falls back to English, then to the key itself; development logs each gap once.

## The check

```bash
make i18n-check                                          # part of make check and CI
npm run i18n-check --workspace mobile -- --verbose       # every literal with its line
npm run i18n-check --workspace mobile -- --area=worker   # one area only
```

`mobile/scripts/check-i18n.mjs` fails when:

- a key exists in one language but is missing or empty in another;
- a key's `{params}` differ between languages;
- a namespace file is missing, or a value is not text;
- the code calls `t('...')` with a key English does not have.

It also scans the screens for user-facing text still written as literals (JSX text, `title`,
`label`, `placeholder`, `accessibilityLabel` and other text props, and strings passed to toasts,
`confirm()` and `Alert.alert`). Every screen has been converted, so the check runs with
**`--fail-on-literals`**: a new untranslated literal fails the check and CI. Text that must stay
as it is (the brand, a unit) goes in `mobile/scripts/i18n-allowlist.json`.

The scanner cannot see text kept in a variable first, so read the screen when converting it.

## Adding a string

1. Pick the namespace by who owns the screen. Reuse a `common` key if one fits.
2. Name the key for what the text is for, not what it says (`emptyTitle`, not `noIssuesYet`),
   in camelCase, letters, digits and `_` only.
3. Add it at the same path to `locales/en/`, `locales/gu/` and `locales/hi/`.
4. Use it with `t('namespace.screen.key')`.
5. Run `make i18n-check`.

Keys are stable: rename one only together with every use, in the same change.

---

Details in the repo:
[mobile/src/i18n/README.md](https://github.com/manthan161203/civic-frontend/blob/development/mobile/src/i18n/README.md),
[mobile/scripts/check-i18n.mjs](https://github.com/manthan161203/civic-frontend/blob/development/mobile/scripts/check-i18n.mjs),
[packages/domain/src/languages.ts](https://github.com/manthan161203/civic-frontend/blob/development/packages/domain/src/languages.ts)
