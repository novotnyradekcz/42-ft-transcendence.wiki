# 🌐 Internationalization & Accessibility

This document details the **Internationalization (i18n)** engine and **WCAG 2.1 AA Accessibility** compliance implementation in **`ft_transcendence` (FT_BBS)**.

---

## 🌍 Internationalization (i18n) Engine

The application features a lightweight, custom client-side internationalization system built with React Context ([i18n.ts](file:///Users/rano/Documents/Other/42/ft_transcendence/42-ft-transcendence/frontend/src/context/language/i18n.ts)).

```mermaid
flowchart LR
    User["👤 User Selection\n(lang cs / UI Switcher)"] --> Context["🌐 LanguageProvider"]
    Context --> Storage["💾 LocalStorage\n(ft_transcendence.lang)"]
    Context --> Interp["🔄 Interpolate Function\nt('Welcome {name}', { name: 'Alice' })"]
    Interp --> Dicts["📚 Dictionaries\n• English (Default)\n• Čeština (cs.ts)\n• Slovenščina (sl.ts)"]
    Dicts --> Render["📺 Rendered Terminal UI"]
```

---

### 1. Supported Languages
The application supports **3 complete language translations**:

| Language | Code | Locale File | Status |
| :--- | :--- | :--- | :--- |
| **English** | `en` | Default Source Keys | Default System Language |
| **Czech (Čeština)** | `cs` | [locales/cs.ts](file:///Users/rano/Documents/Other/42/ft_transcendence/42-ft-transcendence/frontend/src/context/language/locales/cs.ts) | Complete Translation |
| **Slovenian (Slovenščina)** | `sl` | [locales/sl.ts](file:///Users/rano/Documents/Other/42/ft_transcendence/42-ft-transcendence/frontend/src/context/language/locales/sl.ts) | Complete Translation |

---

### 2. Variable Interpolation & React Hook Usage

Translations support dynamic variable substitution using template brackets `{placeholder}`:

```typescript
// Component Usage
import { useTranslation } from "../context/language/i18n";

export function WelcomeBanner({ username }: { username: string }) {
  const { t } = useTranslation();
  return <h1>{t("Welcome back to BBS, {name}!", { name: username })}</h1>;
}
```

---

### 3. Switching Languages via Terminal CLI

Users can switch the interface language dynamically at any time using the terminal command:

```text
lang cs    # Switch UI to Czech
lang sl    # Switch UI to Slovenian
lang en    # Switch UI to English
```

Selection is automatically persisted in `localStorage` under key `ft_transcendence.lang`.

---

## ♿ Accessibility (WCAG 2.1 AA Compliance)

`ft_transcendence` is designed for full compliance with the **Web Content Accessibility Guidelines (WCAG 2.1 AA)**.

---

### 1. Keyboard Navigation & Focus Trapping
* **100% Keyboard Navigable**: All interactive components, terminal commands, sub-menus, and ASCII games can be operated without a mouse.
* **Smart Input Focus Trap**: Typing anywhere in the application automatically directs focus to the terminal prompt input, eliminating accidental focus loss.
* **Standard Key Bindings**:
  * `Escape` or `Ctrl+C`: Navigates back one breadcrumb level (`parentPath`).
  * `Enter`: Executes the typed terminal command or selected menu item.

---

### 2. Screen Reader Accessibility (ARIA Support)
* **ARIA Live Regions**: Output logs and status update areas use `aria-live="polite"` to automatically broadcast changes to assistive technologies (NVDA, JAWS, VoiceOver).
* **Semantic HTML Structure**: Page layout uses HTML5 semantic tags (`<main>`, `<header>`, `<nav>`, `<section>`).
* **Unique Accessible IDs**: Every interactive input and button has a unique, descriptive `id` and `aria-label`.

---

### 3. Visual Accessibility & High Contrast
* **Color Contrast Ratios**: Green CRT (`#00ff00`) and Amber CRT (`#ffb000`) terminal themes meet or exceed WCAG 2.1 AA minimum contrast standards ($\ge 4.5:1$ for standard text).
* **No Reliance on Color Alone**: System states (such as online status, errors, or win/loss results) include textual indicators alongside color coding.

---

## 🎯 Next Steps
* Check out the REST API reference in **[Public REST API Reference](Public-REST-API-Reference)**.
* Check out the 42 subject breakdown in **[42 Module Compliance Matrix](42-Module-Compliance-Matrix)**.
* Check out contribution guidelines in **[Contributing Guide](Contributing-Guide)**.
