# Type-Safe i18n in Next.js: Never Misspell a Translation Key Again 🚀

Are you tired of runtime errors from typos in your translation keys? Do you wish your IDE could autocomplete your i18n messages? I built a tool that automatically generates TypeScript types from your i18n message files, giving you full type safety and autocomplete support in your Next.js applications.

## The Problem

Working with internationalization in Next.js (especially with `next-intl`) is great, but there's one pain point: **no type safety for translation keys**. You're one typo away from a broken translation:

```typescript
// 😱 This will fail at runtime, but TypeScript won't catch it
const t = await getTranslations("HomePage");
const title = t("titl"); // Oops! Should be "title"
```

## The Solution

I created **next-intl-typegen** - a simple Node.js script that scans your JSON message files and automatically generates TypeScript type definitions. Now you get:

- ✅ **Full type safety** - TypeScript catches typos at compile time
- ✅ **Autocomplete** - Your IDE suggests available keys
- ✅ **Zero configuration** - Works out of the box with `next-intl`
- ✅ **Automatic** - Types update when you add new messages

## How It Works

The tool reads your message files and generates types that integrate seamlessly with `next-intl` through TypeScript module augmentation. **No imports needed** - it just works!

### Before (No Type Safety)

```typescript
const t = await getTranslations("HomePage");
const title = t("titl"); // ❌ Runtime error, but TypeScript is happy
```

### After (Full Type Safety)

```typescript
const t = await getTranslations("HomePage");
const title = t("title"); // ✅ Type-safe!
const invalid = t("invalidKey"); // ❌ TypeScript error immediately!
```

## Quick Start

1. **Copy the script** to your project:
   ```bash
   # Download generate-i18n-types.mjs to your project root
   ```

2. **Run it**:
   ```bash
   node generate-i18n-types.mjs
   ```

3. **That's it!** Your types are generated and ready to use.

The script automatically:
- Reads your `defaultLocale` from `src/lib/i18n/routing.ts`
- Scans all JSON files in `src/messages/{locale}/`
- Generates types to `src/lib/i18n/__generated__/types.ts`

## Example

**Your message files:**
```json
// src/messages/en/HomePage.json
{
  "title": "Welcome",
  "description": "Welcome to our website",
  "actions": {
    "login": "Sign In",
    "register": "Create Account"
  }
}
```

**Generated types:**
```typescript
export type Messages = {
  "HomePage": {
    "title": string;
    "description": string;
    "actions": {
      "login": string;
      "register": string;
    };
  };
};

export type Namespace = "HomePage";
```

**Usage in your code:**
```typescript
import { getTranslations } from "next-intl/server";

// Type-safe translation access - works automatically!
const t = await getTranslations("HomePage");
const title = t("title"); // ✅ Autocomplete works!
const invalid = t("invalidKey"); // ❌ TypeScript error!
```

## Features

- 🔍 **Automatic Type Generation** - Scans your message files automatically
- 🎯 **Full Type Safety** - Catch typos at compile time, not runtime
- 🔄 **Namespace Support** - Organizes translations by namespace
- 📝 **Nested Keys** - Handles deeply nested translation objects
- 🚀 **Zero Config** - Works with standard `next-intl` setups
- ⚡ **Fast** - Efficient file reading and type generation
- 🎨 **next-intl Compatible** - Designed specifically for Next.js + next-intl

## Integration

Add it to your build process:

```json
{
  "scripts": {
    "generate:i18n-types": "node generate-i18n-types.mjs",
    "prebuild": "npm run generate:i18n-types",
    "build": "next build"
  }
}
```

Now your types are always up-to-date before building!

## Why This Matters

Type safety isn't just about catching bugs - it's about **developer experience**. With autocomplete and type checking, you can:

- Move faster with confidence
- Refactor safely
- Onboard new developers easier
- Reduce production bugs

## Try It Out

Check out the repository and give it a star if you find it useful:

🔗 **GitHub Repository:** [next-intl-typegen](https://github.com/MostafaKh1/next-intl-typegen)

The tool is MIT licensed and ready to use in your projects. Contributions and feedback are welcome!

---

**What do you think?** Have you struggled with i18n type safety? Let me know in the comments! 👇

#nextjs #typescript #i18n #internationalization #webdev #next-intl #type-safety

