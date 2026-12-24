---
name: codeigniter-cakephp-yii-conventions
description: Writes PHP code in CodeIgniter 4, CakePHP 5 or Yii (Yii 2 or Yii 3) projects following each framework's own conventions - detects framework and version, uses its generators and naming rules, its query builder or ORM with bound parameters, its validation, CSRF and escaping helpers, and its test classes run through its CLI. Use when the user asks to "add a controller/model/migration" or "write tests" in a CodeIgniter, CakePHP or Yii app.
---

# CodeIgniter 4, CakePHP 5 and Yii conventions

Use this for code in a CodeIgniter, CakePHP or Yii application.

## 1. Detect framework and major version

| Signal | Framework |
|---|---|
| `codeigniter4/framework` in composer.json, `spark` file, `app/Config/` | CodeIgniter 4 |
| `cakephp/cakephp` ^5, `bin/cake`, `src/Controller/`, `templates/` | CakePHP 5 (4.x if ^4) |
| `yiisoft/yii2`, `yii` console script, `controllers/` or `frontend/`/`backend/` | Yii 2 |
| `yiisoft/*` packages (e.g. `yiisoft/yii-http`, `yiisoft/config`), `yii` console via `yiisoft/yii-console` | Yii 3 |

Also read `php -v` / `config.platform.php`, two existing controllers and models, and the test folder. Match them. If the version is older than these (CodeIgniter 3, CakePHP 3/4, Yii 1), say the advice differs and ask before continuing.

## 2. Generators and naming

**CodeIgniter 4** (`php spark list`):
- `php spark make:controller Products --restful`, `make:model Product`, `make:migration CreateProducts`, `make:entity`, `make:filter`.
- Controllers in `app/Controllers` (PascalCase, extend `BaseController`); models `app/Models/ProductModel.php` with `$table`, `$allowedFields`, `$validationRules`.
- Routes in `app/Config/Routes.php`; prefer explicit routes over auto-routing (auto-routing legacy is off by default in 4.2+).
- Migrate: `php spark migrate`.

**CakePHP 5** (`bin/cake bake`):
- `bin/cake bake controller Articles`, `bake model Articles`, `bake migration CreateArticles title:string body:text`, `bake template Articles`.
- Conventions: table `articles` (plural, snake_case) → `ArticlesTable` in `src/Model/Table`, entity `Article` in `src/Model/Entity`; controller `ArticlesController`; templates in `templates/Articles/`.
- Migrate: `bin/cake migrations migrate`.

**Yii 2** (`php yii help`):
- Gii for scaffolding (`php yii gii/model --tableName=product --modelClass=Product`, `gii/crud`), migrations `php yii migrate/create create_product_table`, `php yii migrate`.
- ActiveRecord models in `models/`, controllers `ProductController` with `actionIndex()`.

**Yii 3**: packages are composed per app (templates such as `yiisoft/app`); use the app's console commands (`./yii list`), PSR-7/PSR-15 handlers and the DI container config in `config/`. Check which packages (`yiisoft/db`, `yiisoft/active-record`, `yiisoft/validator`) the app actually installed before using them.

## 3. Database: query builder or ORM, always bound

- CodeIgniter: `$model->where('status', $status)->findAll()`, `$db->table('products')->where('id', $id)->get()`; raw: `$db->query('SELECT * FROM p WHERE id = ?', [$id])`.
- CakePHP: `$this->Articles->find()->where(['status' => $status])`; raw only via `$connection->execute($sql, [$v])`.
- Yii 2: `Product::find()->where(['status' => $status])->all()`, `->andWhere(['like', 'name', $q])`; raw `Yii::$app->db->createCommand('... = :id', [':id' => $id])`.
- Never concatenate user input into SQL strings, including `ORDER BY` columns (allow-list them).
- Mass assignment: CodeIgniter `$allowedFields`, CakePHP entity `$_accessible`, Yii 2 `rules()` with `safe` scenarios.

## 4. Validation, CSRF, escaping

| | Validation | CSRF | Output escaping |
|---|---|---|---|
| CodeIgniter 4 | `$this->validate($rules)` / model `$validationRules` | `csrf` filter in `app/Config/Filters.php`, `csrf_field()` in forms | `esc($value)` |
| CakePHP 5 | `validationDefault(Validator $v)` in Table | `CsrfProtectionMiddleware` in `Application::middleware()`; FormHelper adds token | `h($value)` |
| Yii 2 | model `rules()` + `$model->validate()` | `enableCsrfValidation` (on by default); `ActiveForm` adds token | `Html::encode($value)` |
| Yii 3 | `yiisoft/validator` rules/attributes | `yiisoft/csrf` middleware | `Html::encode()` from `yiisoft/html` |

Apply all three on every form and view. Escape at output; never mark user input as raw.

## 5. Tests

- CodeIgniter 4: extend `CodeIgniter\Test\CIUnitTestCase`; feature tests with `FeatureTestTrait` (`$this->get('/products')`), database tests with `DatabaseTestTrait`. Run `composer test` or `vendor/bin/phpunit`.
- CakePHP 5: extend `Cake\TestSuite\TestCase`; controller tests with `IntegrationTestTrait` (`$this->get('/articles')`, `$this->assertResponseOk()`); fixtures in `tests/Fixture` (`bin/cake bake fixture Articles`). Run `vendor/bin/phpunit`.
- Yii 2: Codeception (`vendor/bin/codecept run`) with `unit`, `functional` suites as the app template sets up.
- Yii 3: PHPUnit (`vendor/bin/phpunit`) or Codeception, as in the app.

Cover the happy path, invalid input (validation errors shown), CSRF failure (403/400) and unauthorized access.

## Output

```
Framework: <name> <version>, PHP <ver>
Files created/changed:
| File | Purpose | Generated by |
|---|---|---|
Commands to run:
<generator, migration and test commands in order>
Tests: <command> — <result>
```
