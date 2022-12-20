# Style Guide

We will follow a combination of [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html) and the [Vue Style Guide](https://v2.vuejs.org/v2/style-guide).

# Naming style

Source: [identifiers](https://google.github.io/styleguide/tsguide.html#identifiers)

## Class/enums/type parameters

- **Pascal case**: every word is capitalized, no underscores.
    
    e.g. `JustANormalClass`, `Array<T>`
    
- Do not mark interfaces specially (NOT `IMyInterface` or `MyFooInterface`). Instead give it a name that expresses why the interface exists in the first place (e.g. `class TodoItem` and `interface TodoItemStorage`).

## Variable/function/property

- **Camel case**: first word lowercase, every other word capitalized, no underscores.
- Private variables **MUST NOT** be prefixed with `_`
    
    e.g. `myFunction` , `classVariable`
    

## Global constants (including enum values)

- **Uppercase**, words separated by underscores.
    
    e.g. `SPECIAL_NUMBER`
    

## File names

- **Pascal case**

### Vue-specific styling

- Base components (app-wide reusable components like a button or a modal) should all start with the same prefix (like Base or App), e.g. `BaseButton.vue`, `AppButton.vue`
- Component names should be multi-worded to prevent conflict, e.g. `TodoButton` instead of just `Button`.
- Child components that are tightly coupled with their parent should include the parent name as a prefix. [[source](https://v2.vuejs.org/v2/style-guide/?redirect=true#Tightly-coupled-component-names-strongly-recommended)]
    
    e.g. `TodoList.vue`, `TodoListItem.vue`, `TodoListItemButton.vue`
    
    **Do this instead of nesting subdirectories**. 
    More detail on file structure: [how to structure a large-scale Vue application](https://vueschool.io/articles/vuejs-tutorials/how-to-structure-a-large-scale-vue-js-application/)
    
- Component names should start with the highest-level (often most general) words and end with descriptive modifying words. [[source](https://v2.vuejs.org/v2/style-guide/?redirect=true#Order-of-words-in-component-names-strongly-recommended)]
    
    `SearchButtonClear.vue` instead of `ClearSearchButton.vue`
    
    `SearchButtonRun.vue` instead of `RunSearchButton.vue`
    
- Use full words over abbreviations, e.g. `StudentDashboardSettings.vue` instead of `SdSettings.vue`

# Indentation

2 spaces

# Specific sections to pay attention to

- [Symbol visibility](https://google.github.io/styleguide/tsguide.html#visibility)
- [Instantiating primitive types](https://google.github.io/styleguide/tsguide.html#primitive-types-wrapper-classes)
- [Commenting styles](https://google.github.io/styleguide/tsguide.html#jsdoc-vs-comments)

# Setting up ESLint and Prettier

- **[Skip this step if using Docker environment]** Use the `npm` setup options to include JEST, ESLint, and Prettier.
    - This should automatically download the packages and create the necessary `.eslintrc.js` and `.prettierrc` files.
- Install the following VS Code extensions:
    - [Vue Language Features (Volar)](https://marketplace.visualstudio.com/items?itemName=Vue.volar)
    - [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
    - [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- Open your VS Code User Settings by:
    - Opening the Command Palette (shift + cmd + P)
    - Typing “user settings” and selecting “Preferences: Open User Settings (JSON)”
    - Adding the following blocks:
    
    ```json
	"[typescript][javascript][vue]": {
		"editor.defaultFormatter": "esbenp.prettier-vscode",
		"editor.tabSize": 2,
		"editor.formatOnSave": true, // runs Prettier on save
		"editor.codeActionsOnSave": { // lints on save
			"source.fixAll.eslint": true
		}
	},
    ```
    
- Put the following in your `.prettierrc` :

```json
  "semi": true,
  "trailingComma": "all",
  "printWidth": 80,
```

- To fix conflicts between Prettier and ESLint, add the following under “rules” in your `.eslintrc.js` file
```js
  rules: {
    indent: 0,
    "prettier/prettier": ["error", { singleQuote: false }],
    "@typescript-eslint/typedef": [
      "error",
      {
        arrowParameter: true,
        parameter: true,
      },
    ],
    // "@typescript-eslint/no-inferrable-types": "error",
    // "@typescript-eslint/interface-name-prefix": "error",
    // "@typescript-eslint/explicit-function-return-type": "error",
    // "@typescript-eslint/explicit-module-boundary-types": "error",
  },
```