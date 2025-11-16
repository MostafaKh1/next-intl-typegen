# i18n TypeScript Type Generator

A powerful Node.js script that automatically generates TypeScript type definitions for your internationalization (i18n) messages. This tool reads your JSON message files and creates fully typed interfaces, ensuring type safety and autocomplete support for your translation keys.

## ✨ Features

- 🔍 **Automatic Type Generation**: Scans your message files and generates TypeScript types automatically
- 🎯 **Type Safety**: Full TypeScript support for translation keys and namespaces
- 🔄 **Namespace Support**: Organizes translations by namespace for better structure
- 📝 **Nested Key Support**: Handles deeply nested translation objects
- 🚀 **Zero Configuration**: Works out of the box with standard i18n setups
- ⚡ **Fast**: Efficient file reading and type generation
- 🎨 **use-intl Compatible**: Designed to work seamlessly with `next-intl` and `use-intl`

## 📋 Prerequisites

- Node.js 18+ (for ES modules support)
- A project using i18n with JSON message files
- TypeScript project

## 🏗️ Project Structure

This script expects the following project structure:

```
your-project/
├── src/
│   ├── lib/
│   │   └── i18n/
│   │       ├── routing.ts          # Contains defaultLocale configuration
│   │       └── __generated__/      # Generated types (created automatically)
│   │           └── types.ts
│   └── messages/
│       └── en/                     # Default locale directory
│           ├── common.json
│           ├── HomePage.json
│           └── ...
└── generate-i18n-types.mjs
```

## 📦 Installation

1. Copy `generate-i18n-types.mjs` to your project root or `scripts/` directory
2. Make sure your project structure matches the expected format above

## 🚀 Usage

### Basic Usage

Run the script from your project root:

```bash
node generate-i18n-types.mjs
```

Or if placed in a `scripts/` directory:

```bash
node scripts/generate-i18n-types.mjs
```

### Integration with package.json

Add a script to your `package.json`:

```json
{
  "scripts": {
    "generate:i18n-types": "node generate-i18n-types.mjs"
  }
}
```

Then run:

```bash
npm run generate:i18n-types
```

### Pre-build Hook

You can also run it automatically before building:

```json
{
  "scripts": {
    "prebuild": "node generate-i18n-types.mjs",
    "build": "next build"
  }
}
```

## 📖 How It Works

1. **Reads Configuration**: Extracts the `defaultLocale` from `src/lib/i18n/routing.ts`
2. **Scans Messages**: Reads all JSON files from `src/messages/{defaultLocale}/`
3. **Generates Types**: Creates comprehensive TypeScript type definitions including:
   - `Messages`: Complete type structure of all messages
   - `Namespace`: Union type of all namespace names
   - `NamespaceKey<N>`: Keys available for a specific namespace
   - `TranslationKey`: All possible translation keys (namespace.key format)
4. **Outputs Types**: Writes generated types to `src/lib/i18n/__generated__/types.ts`

## 📝 Example

### Input: Message Files

**src/messages/en/HomePage.json**
```json
{
  "title": "Welcome",
  "description": "Welcome to our website",
  "actions": {
    "login": "Sign In",
    "register": "Create Account"
  }
}
```

**src/messages/en/common.json**
```json
{
  "buttons": {
    "save": "Save",
    "cancel": "Cancel"
  }
}
```

### Output: Generated Types

**src/lib/i18n/__generated__/types.ts**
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
  "common": {
    "buttons": {
      "save": string;
      "cancel": string;
    };
  };
};

export type Namespace = "HomePage" | "common";
export type TranslationKey = "HomePage.title" | "HomePage.description" | "HomePage.actions.login" | "HomePage.actions.register" | "common.buttons.save" | "common.buttons.cancel";
```

### Usage in Code

**Basic Usage (No Import Required)**

The generated types work automatically through module augmentation. You don't need to import anything for basic type safety:

```typescript
import { getTranslations } from "next-intl/server";

// Type-safe translation access - works automatically!
const t = await getTranslations("HomePage");
const title = t("title"); // ✅ Type-safe
const invalid = t("invalidKey"); // ❌ TypeScript error
```

**Explicit Type Usage (Import Required)**

Only import types when you need to use them explicitly in your code:

```typescript
import { getTranslations } from "next-intl/server";
import type { Namespace, TranslationKey } from "@/lib/i18n/__generated__/types";

// Type-safe namespace variables
const namespace: Namespace = "HomePage"; // ✅
const invalidNamespace: Namespace = "Invalid"; // ❌ TypeScript error

// Type-safe function parameters
function handleTranslation(key: TranslationKey) {
  // ...
}
```

## 🔧 Configuration

### Custom Paths

To customize paths, modify these variables in the script:

```javascript
const routingPath = path.join(projectRoot, "src", "lib", "i18n", "routing.ts");
const messagesDir = path.join(projectRoot, "src", "messages");
const outputDir = path.join(projectRoot, "src", "lib", "i18n", "__generated__");
```

### Routing File Format

The script expects `routing.ts` to contain:

```typescript
export const routing = defineRouting({
  defaultLocale: "en", // This value is extracted
  // ... other config
});
```

## 🎯 Generated Types Reference

### `Messages`
Complete type structure representing all message files.

### `Namespace`
Union type of all namespace names (e.g., `"HomePage" | "common"`).

### `NamespaceKey<N>`
Generic type that returns all keys for a specific namespace.

```typescript
type HomePageKeys = NamespaceKey<"HomePage">; 
// "title" | "description" | "actions.login" | "actions.register"
```

### `TranslationKey`
Union type of all translation keys in `namespace.key` format.

### `defaultLocale`
Constant string literal of the default locale.

### `namespaces`
Constant array of all namespace names.

## 🤝 Integration with next-intl

This script is designed to work seamlessly with `next-intl`. The generated types automatically extend the `use-intl` module types through module augmentation:

```typescript
declare module "use-intl" {
  interface AppConfig {
    Messages: Messages;
  }
}
```

**No imports required!** This ensures type safety throughout your Next.js application automatically when using `next-intl` functions like `getTranslations()`, `useTranslations()`, etc. The types are picked up automatically by TypeScript - you only need to import the types if you want to use them explicitly in your own code.

## 🐛 Troubleshooting

### Script fails to find routing.ts
- Ensure `src/lib/i18n/routing.ts` exists
- Check that the file contains `defaultLocale` configuration

### No messages found
- Verify that `src/messages/{defaultLocale}/` directory exists
- Ensure JSON files are present in the directory
- Check that files have `.json` extension

### Type errors after generation
- Run the script again to regenerate types
- Ensure your message JSON files are valid
- Check that TypeScript can resolve the generated types path

## 📄 License

MIT License - feel free to use this in your projects!



## 📧 Support

If you encounter any issues or have questions, please open an issue on GitHub.

---

**Made with ❤️ for type-safe internationalization**


