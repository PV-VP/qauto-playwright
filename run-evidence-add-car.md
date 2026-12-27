# Run evidence

- Tool: Claude (чат у застосунку Claude) для підготовки тесту; Playwright CLI 1.62.1 (сесія lecture07) для огляду локаторів, команди виконував студент у власному терміналі. Codex не використовувався.
- Command: `npx playwright test tests/add-car.spec.ts --project=chromium`
- Timestamp: `2026-12-27T09:50:00+01:00` (орієнтовно, за часом повідомлення з результатом)
- Environment: Windows (win32 x64), Node v24.21.0, Playwright Chromium, https://qauto.forstudy.space без credentials у файлах
- Actual (дослівно):

```
Running 1 test using 1 worker

  ok 1 [chromium] › tests\add-car.spec.ts:3:5 › guest can add Audi TT to Garage (4.1s)

  1 passed (4.7s)
```

Preflight (`npm run preflight`, виконано студентом до огляду локаторів):

```
Node: v24.21.0
Platform: win32 x64
QAuto base URL: default public URL from config
HTTP credentials configured: true
Playwright CLI: Version 1.62.1
Playwright CLI Chromium ready: true
Playwright CLI config ready: true
Course project structure: OK
```

(Також був DeprecationWarning DEP0190 від Node; на результат не вплинув.)

| Елемент | Джерело |
|---|---|
| setup | `page.goto('/')`, baseURL з `playwright.config.ts` |
| locator/action | `getByRole('button', { name: 'Guest log in' })`, `getByRole('button', { name: 'Add car' })`, `getByLabel('Brand')`, `getByLabel('Model')`, `getByLabel('Mileage')`, `getByRole('button', { name: 'Add', exact: true })` — отримані через Playwright CLI (snapshot, generate-locator) і перевірені виконанням сценарію через run-code |
| assertions | `toHaveURL(/panel\/garage/)` двічі (після Guest log in і після додавання), `getByText('Audi TT', { exact: true })` visible — локатор з generate-locator |

- FACTS: у поточному UI Brand/Model — select з id addCarBrand/addCarModel, Mileage — input type=number з id addCarMileage; data-testid немає. Кнопка Add неактивна, доки Mileage порожнє. Після додавання в Garage з'являється картка з текстом `Audi TT`. Запуск: 1 passed.
- ASSUMPTIONS: файлу `cases/qauto/requirements/add-car.md`, на який посилається spec, у starter-архіві немає, тому правила Brand/Model/Mileage перевірені лише за живим UI. Погодження кроків (spec, огляд через CLI, запуск) давались студентом вільним текстом у чаті, а не фразами APPROVE SPEC / APPROVE CLI INSPECTION / APPROVE RUN.
- RISKS: тест залежить від живого сайту; у гостьовому режимі зміни не зберігаються; `getByText('Audi TT')` не має стабільного test id; виконано один запуск. Під час огляду агент помилково вивів вміст локального `.playwright/cli.config.json` у свій термінал; файл у `.gitignore`, у репозиторій і в цей файл не потрапляє.
- HUMAN CORRECTION: студент попросив спочатку шукати унікальні ідентифікатори елементів; перевірено HTML — `id` є у полів форми, `data-testid` немає, `getByLabel` прив'язаний до цих id через `<label for>`.
- DECISION: `ACCEPT` — тест виконано фактичним запуском, результат passed підтверджений виводом.
