# Create playwright project
* https://playwright.dev/

## Create playwright project
* folder = `tests`
* TypeScript
```
$npm init playwright@latest
```

project structure
```
├── tests
│   └── example.spec.ts
└── playwright.config.ts
```

## Config file `playwright.config.ts`
```
fullyParallel: false,

reporter: [['html', { open: 'never' }]],

projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
],
```

## Run test
```
$npx playwright test

$npx playwright test --headed

$npx playwright test --ui
```