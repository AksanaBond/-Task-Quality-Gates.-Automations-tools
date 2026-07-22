# -Task-Quality-Gates.-Automations-tools
## What should be done

1. Set up Prettier and configure it
2. Set up EsLint and configure it
3. Add both scripts to package.json to run linters
4. Run both linters on new CI job (place this job before jobs with UI and API tests)


## Prerequisites

- Node.js 18 or higher
- npm or yarn

## Setup & Installation

1. Clone the repository.
2. Ensure you have Node.js installed (v18 or higher recommended).
3. Install dependencies

```bash
npm install
```


## Linting
 To check the code for style and syntax errors using ESLint (Airbnb style), run:

```bash
npm run lint
```

## To fix

```bash
npm run lint:fix
```

## Code formatter

```bash
npm run format
```

