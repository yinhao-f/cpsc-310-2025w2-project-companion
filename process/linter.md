# Formatting and Lint

You may have noticed the project uses two static analysis tools: code formatters and linters:

Formatters: Enforce consistent code syntax.
  - What: Specify tabs vs. spaces, line length, whitespace, etc.
  - Why: Aid collaboration and readability.
  - How: We use a common formatter called Prettier.

Linters: Enforce good semantics of code (as well as syntax).
  - What: Disallow unused variables & misused promises, obligate specifying function type, etc.
  - Why: Prevent defects, or changes that commonly evolve into defects.
  - How: We use a linter called descriptive which extends rules from ESLint and Typescript-ESLint but are specifically tailored to the needs of 310.

Both formatters and linters are used by most industrial teams to make it easier for developers to collaborate by making code easier to read, understand, and maintain. 

We have chosen the following default lint rules for the project:

<iframe src="https://docs.google.com/spreadsheets/d/e/2PACX-1vRgqGjtYkvUBD2duS0_jZAuEcQYUfDugJdhx7nG6PJKycICCW6H3Humh0ejVebTuAiBo26ii81qx6bv/pubhtml?gid=0&amp;single=true&amp;widget=true&amp;headers=false"></iframe>

## Customizing your usage

Static analysis tools are only as useful as their users find them to be. Therefore, you are allowed to modify your usage of static analysis in the following ways:

**Linting:**

You and your partner may modify the `.eslintrc.js` file to whatever fits your needs, adding, removing, or modifying any rules (you may use any rules from the `descriptive`, `eslint`, or `typescript-eslint` plugins). Whatever rules are specified in your file will also be the ones run by AutoTest in its linting phase.

If you remove or rename `.eslintrc.js`, lint will be skipped by AutoTest; if you later re-commit `.eslintrc.js` lint will once again be checked by AutoTest. Be sure to discuss with your partner before making any changes, since it will apply to the entire project repository once committed.

**Formatting:**

You may NOT modify formatting from the default settings. Prettier is opinionated about how code is formatted (and not allowing much customization) so there is no need to deviate from this (and your IDE should handle formatting automatically if configured properly!). This also solves a common source of challenges (and merge conflicts) for 310 teams, so code must always conform to formatting style guide.

## Configuring Your IDE for Lint/Prettier

Configuring your IDE so that it works with static analysis tools will ensure that your development process is smooth (and saves you time!). For CPSC 310, we use two static analysis tools: [Prettier](https://prettier.io/docs/en/index.html), a code formatter, and [ESLint](https://eslint.org/), a linter, and these can both be integrated into several popular IDE's!

### IntelliJ & Webstorm

Configuring Prettier and Lint in Jetbrains-based IDEs (including IntelliJ and Webstorm) is striaghtforward:

* Prettier provides comprehensive documentation to [configure prettier](https://prettier.io/docs/en/webstorm) for these platforms.

* The Jetbrains documentation for [enabling automatic linting](https://www.jetbrains.com/help/webstorm/eslint.html#ws_js_eslint_activate) is also available.

When this is complete, the IDE should automatically highlight lint and formatting errors on save:

### Visual Studio Code (VSCode)

1. Install the [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) and [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) extensions in VSCode (`Settings -> Extensions`).

1. Execute `yarn install` in the terminal for your repository.

1. Add the following configuration to your personal settings by running the `Preferences: Open User Settings (JSON)` command in the Command Palette (Ctrl+Shift+P) within VSCode.
```json
{
	"editor.defaultFormatter": "esbenp.prettier-vscode",
	"eslint.useFlatConfig": false,
	"eslint.problems.shortenToSingleLine": true,
	"eslint.run": "onSave",
	"prettier.useTabs": true,
	"editor.formatOnPaste": true,
	"editor.formatOnSave": true,
	"prettier.prettierPath": "./node_modules/prettier"
}
```

This adds the ability for VSCode to format your code according to Prettier's guidelines, and highlight ESLint lint errors directly in your IDE.

During this process you may have to restart VSCode a couple of times to get the configuration fully activated.