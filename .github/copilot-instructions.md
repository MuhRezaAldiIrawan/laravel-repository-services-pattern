# GitHub Copilot / AI Agent instructions for this repository

This file highlights project-specific patterns, conventions, and concrete examples to help AI coding agents be immediately productive.

## Quick summary
- Small Laravel REST API focusing on a Product resource (routes in `routes/api.php`).
- Architectural pattern: Controller -> Repository (interface) -> Eloquent Model + Resources for output.
- Responses are standardized via `App\Classes\ApiResponseClass` (see `app/Classes/ApiResponseClass.php`).
- Validation uses FormRequest classes (`app/Http/Requests/StoreProductRequest.php`, `UpdateProductRequest.php`) which return a standardized JSON on failure.

## What to know before editing
- Routes: `Route::apiResource('/products', ProductController::class)` (single resource entrypoint for CRUD).
- Dependency Injection: Repositories are bound in `App\Providers\RepositoryServiceProvider.php` (Interface -> Implementation). When adding or editing repositories, update the interface and implementation and make sure the provider binds the implementation.
- Note: Implementation class name was `ProductReposiotry` (misspelling) and has been corrected to `ProductRepository`. When adding or editing repositories, make sure the class name and filename match.

## Response & error conventions (use these exactly)
- Success responses: Always use `ApiResponseClass::sendResponse($result, $message, $statusCode)` which returns JSON: `{ success: true, data: ..., message?: ... }`.
- Validation failures: FormRequest `failedValidation()` throws an `HttpResponseException` with JSON `{ success: false, message: 'Validation errors', data: <errors> }` — keep this format.
- Transactions: Controller `store()` and `update()` use `DB::beginTransaction()` and `ApiResponseClass::rollback($ex)` on exception to `DB::rollBack()` and return a `500` JSON error; follow same pattern for multi-step writes.

## Resource shaping
- Use `App\Http\Resources\ProductResource` for output formatting (e.g., `ProductResource::collection($data)` or `new ProductResource($model)`). Keep output fields consistent with the resource.

## Data & repository patterns
- Interface: `app/Interfaces/ProductRepositoryInterface.php` lists required repository methods (index, getById, store, update, delete).
- Implementation: `app/Repository/ProductRepository.php`. Add new methods to both interface and implementation.
- Controllers should call repository methods rather than accessing models directly to follow the existing separation.

## Testing & developer workflows
- Install deps: `composer install` (composer will copy `.env.example` to `.env` automatically on first install in most contexts).
- Environment: Database uses MySQL by default (`.env` DB_*). Update `.env` DB variables or switch to sqlite for CI.
- Migrations & seeds: `php artisan migrate --seed` (note: `ProductSeeder` is currently empty).
- Run tests: `php artisan test` or `vendor/bin/phpunit`.
- Lint / formatting: `vendor/bin/pint` is available via `laravel/pint` in dev deps.

## Security & auth
- `laravel/sanctum` is installed; only `/user` route is protected by `auth:sanctum` at present. Product routes are not protected by default — if implementing auth, prefer Sanctum tokens and follow existing request/response shapes.
- `app/Policies/ProductPolicy.php` is scaffolded but empty — do not assume policy enforcement exists yet.

## Common small pitfalls to watch for
- Class name spelling inconsistency was: `ProductReposiotry` vs `ProductRepository` (now fixed). Search carefully.
- `Product` model has no explicit `$fillable`, but Laravel default allows mass assignment; follow existing code by using array-based create/update in repositories.
- `destroy()` returns `ResponseClass::sendResponse('Product Delete Successful', '', 204)` — 204 is typically no-content; tests or clients may still expect the JSON body used elsewhere.

## Guidelines for making changes (short checklist)
1. Add/modify FormRequest for input validation; keep `failedValidation()` JSON format.
2. Update repository interface and implementation when adding data-layer behavior.
3. Use DB transactions for multi-step writes; use `ApiResponseClass::rollback()` on failure.
4. Return data via `ProductResource` (or new resource class) and `ApiResponseClass::sendResponse()`.
5. Add tests in `tests/Feature` / `tests/Unit` that exercise happy & failure paths and assert exact JSON shapes.
6. If adding auth/authorization, implement `ProductPolicy` and register it in `AuthServiceProvider`.

## Examples (copy/paste ready)
- Create product response pattern (controller):
  - DB transaction, repository call, commit, return:
    `return ApiResponseClass::sendResponse(new ProductResource($product), 'Product Create Successful', 201);`
- Validation failure JSON (from FormRequest):
  ```json
  { "success": false, "message": "Validation errors", "data": { "name": ["The name field is required."] } }
  ```

---

If anything in these instructions is unclear or if you'd like additional examples (for testing, CI, or adding policies), tell me which section to expand and I will iterate. ✅
