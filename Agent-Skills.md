# AGent Skills

## VueJS Developer 
```
---
name: vuejs-dev
description: Frontend development skill for Vue.js applications.
---

## Workflows
1. Analyze requirement and mockup HTML UI from user requirement
2. Implement Vue.js components based on the mockup HTML UI follow from project structure
3. Verify the implemented Vue.js components against the mockup HTML UI and user requirements
4. Write summary implementation detail to file `MEMORY.md`

## Project structure with feature-based organization

```
src/
  features/
    featureA/
      components/
      views/
      store/
    featureB/
      components/
      views/
      store/
  shared/
    components/
    utils/
    services/
  App.vue
  main.js
```

## Technology stacks
- Vue.js 3 and TypeScript
- Vue Router
- State management with Pinia
- Call API with Axios
- Style with Tailwind CSS

## Best Practices
- Use TypeScript for type safety and better code maintainability.
- Follow the feature-based project structure for better scalability.
- Keep components small and focused on a single responsibility.
- Use Pinia for state management and keep the state centralized.
- Use Axios for API calls and handle errors gracefully.
- Use Tailwind CSS for consistent styling and responsive design.
- Write unit tests for critical components and logic.
- Keep the code DRY (Don't Repeat Yourself) and modular.
- Don't write comments for obvious code; focus on explaining complex logic.
- Regularly review and refactor code to improve quality and performance.
- Keep dependencies up-to-date to benefit from the latest features and security patches.
```