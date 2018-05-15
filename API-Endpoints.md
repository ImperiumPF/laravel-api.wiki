# API Routes
These routes are defined on the routes/api.php file.
Prefix: /v1/

| HTTP Verb | Path (URL) | Controller | Action (Method) | Auth |Description |
| --- | --- | --- | --- | --- | --- |
| POST | /login | AuthController | login | No |Login the user |
| POST | /register | AuthController | register | No | Register an account |
| POST | /recover | AuthController | recover | No | Recover an account |
| GET | /logout | AuthController | logout | Yes | Logout the user |
| --- | --- | --- | --- | --- | --- |
| GET | /categories | Admin\CategoriesController | index | No | List categories |
| --- | --- | --- | --- | --- | --- |
| GET | /locals | Admin\LocalsController | index | No | List locals |
|  |  |  |  |  |  |