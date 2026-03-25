This document describes the development best practices applied in the project, with references to the files and lines of code where they can be observed.

---

## 1. TypeScript with Strict Typing

The project is written entirely in TypeScript, which allows errors to be caught at compile time and makes the code more maintainable and self-documenting.

### 1.1 Using `import type` for type-only imports

```ts
// src/controllers/HomeController.ts
import type { Request, Response } from "express";
```

Using `import type` ensures that type imports are erased by the compiler without generating unnecessary JavaScript output. This is a recommended practice in modern TypeScript.

### 1.2 Well-defined interfaces in a dedicated layer

```ts
// src/types/index.ts
export interface SeoMetadata {
  description: string;
  imageUrl?: string;
  title: string;
}

export interface ViewModel {
  seo: SeoMetadata;
}
```

Interfaces are centralized in the `src/types/` directory, separating type definitions from business logic. The `imageUrl` property correctly uses `?` (optional) to indicate it is not required in every view.

### 1.3 Using the `Omit<>` utility type

```ts
// src/data/results.ts
const baseCase: Omit<ResultCase, "description" | "title"> = {
  after: "",
  afterLabel: "Despues",
  before: "",
  beforeLabel: "Antes",
  image: ""
};
```

`Omit<>` is used to define a shared base object for the result cases, avoiding property duplication while letting the compiler validate the structure.

### 1.4 Literal union type key system for SEO

```ts
// src/config/seo.ts
type SeoKey =
  | "about"
  | "beforeAfter"
  | "contact"
  | "facilities"
  | "home"
  | "results"
  | "staff"
  | "treatments";
```

The SEO dictionary keys are typed as a literal union type. This means calling `getSeoMetadata()` with an invalid key becomes a compile-time error rather than a runtime bug.

---

## 2. Layered Architecture (Separation of Concerns)

The project follows a clear architecture with well-defined responsibilities per directory:

| Directory      | Responsibility                                         |
|----------------|--------------------------------------------------------|
| `routes/`      | Map URLs to their corresponding controllers            |
| `controllers/` | Handle incoming requests and delegate to services/views|
| `services/`    | Business logic and data preparation                    |
| `data/`        | Static application data                                |
| `types/`       | TypeScript interfaces and types                        |
| `config/`      | Centralized configuration (SEO, constants)             |
| `views/`       | EJS presentation templates                             |

This separation makes the project easier to maintain, test, and evolve.

---

## 3. ES Modules (ESM) with the `node:` Prefix

```ts
// src/index.ts
import { existsSync } from "node:fs";
import { dirname, join } from "node:path";
import { fileURLToPath } from "node:url";
```

The project uses native ES Modules instead of CommonJS (`require`). In addition, built-in Node.js modules are imported with the `node:` prefix, which is the recommended convention since Node.js 14.18+ to clearly distinguish them from third-party packages.

---

## 4. Environment-Aware Path Resolution

```ts
// src/index.ts
const localPublicDirectory = join(currentDirectory, "..", "public");
const buildPublicDirectory = join(currentDirectory, "public");
const publicDirectory = existsSync(buildPublicDirectory)
  ? buildPublicDirectory
  : localPublicDirectory;
```

The app automatically detects whether it is running from the source directory (`src/`) or from the build output, and resolves the static files directory accordingly. This eliminates the need for separate manual configurations for development and production.

---

## 5. Centralized SEO Configuration

```ts
// src/config/seo.ts
const seoDictionary: Record<SeoKey, SeoMetadata> = { ... };

export function getSeoMetadata(key: SeoKey): SeoMetadata {
  return seoDictionary[key];
}
```

All SEO metadata (titles, descriptions, OG images) is centralized in a single configuration file typed as `Record<SeoKey, SeoMetadata>`. Changing a page title only requires editing one place. The `getSeoMetadata` function encapsulates access to the dictionary.

---

## 6. Global Template Variables with `app.locals`

```ts
// src/index.ts
app.locals.defaultImageUrl = "/img/default.svg";
app.locals.siteName = "Dental Expertos";
```

Instead of passing variables like the site name in every `response.render()` call, they are registered in `app.locals`. This makes them automatically available in all views without repetition.

---

## 7. Unused Parameters Convention with `_` Prefix

```ts
// src/controllers/HomeController.ts
public static index(_request: Request, response: Response): void {
```

```ts
// src/index.ts
app.use((error: Error, _request: express.Request, response: express.Response, _next: express.NextFunction) => {
```

Parameters required by the Express function signature but not used in the implementation are prefixed with `_`. This convention signals to the compiler and other developers that the omission is intentional, not an oversight.

---

## 8. Controllers with Static Methods

```ts
// src/controllers/HomeController.ts
class HomeController {
  public static index(_request: Request, response: Response): void {
    response.render("home/index", {
      seo: getSeoMetadata("home")
    });
  }
}
```

Controllers use `static` methods, which allows them to be passed directly as route handlers without needing to instantiate the class or bind the context. This keeps the router code simple and clean.

---

## 9. Isolated Express Router

```ts
// src/routes/index.ts
const router = Router();

router.get("/", HomeController.index);
router.get("/antes-y-despues", MediaController.beforeAfter);
// ...

export default router;
```

Routes are defined in a dedicated Express `Router` and mounted onto the app with `app.use("/", indexRouter)`. This decouples route definitions from the application setup and makes it straightforward to add more routers in the future (e.g., API routes under `/api`).

---

## 10. Explicit Error Handlers

```ts
// src/index.ts — 404 handler
app.use((_request, response) => {
  response.status(404).send("Ruta no encontrada");
});

// Express error handler (4-parameter signature)
app.use((error: Error, _request: express.Request, response: express.Response, _next: express.NextFunction) => {
  console.error(error);
  response.status(500).send("Error interno del servidor");
});
```

The app explicitly defines a handler for unmatched routes (404) and a global error middleware (using the 4-parameter signature that Express requires to recognize it as an error handler). Both are placed at the end of the middleware pipeline, respecting Express's execution order.

---

## 11. Spread Operator to Avoid Data Duplication

```ts
// src/data/results.ts
export const resultCases: ResultCase[] = [
  {
    ...baseCase,
    after: "/assets/results/case-1-after.jpg",
    before: "/assets/results/case-1-before.jpg",
    description: "Mejora estetica...",
    title: "Diseno de Sonrisa"
  },
  // ...
];
```

A `baseCase` object is defined with the default values shared across all cases, and the spread operator `...` is used to extend it. Each entry only declares what differs, reducing repetition and making shared values easier to update.

---

## 12. Service Layer with a Typed Return Interface

```ts
// src/services/resultsService.ts
interface ResultsPageData {
  cases: ResultCase[];
}

class ResultsService {
  public static getPageData(): ResultsPageData {
    return {
      cases: resultCases
    };
  }
}
```

The service defines a local `ResultsPageData` interface to type its return value. This establishes an explicit contract between the service layer and the controller that consumes it, making future changes (e.g., adding pagination) easier without breaking the contract.

---

## 13. Environment Variable for Port Configuration

```ts
// src/index.ts
const port = Number(process.env.PORT ?? 3000);
```

The port is read from the `PORT` environment variable with a default fallback of `3000`. This allows the app to be deployed in different environments (development, staging, production) without modifying the source code.
