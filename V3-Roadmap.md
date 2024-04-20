- Azure Custom Handler
    - https://github.com/mildronize/azure-functions-with-bun-hono?tab=readme-ov-file
    - Note: Functions is not a standard reverse proxy. Some features such as response streaming, HTTP/2, and WebSockets are not available
- Nammatham should run outside Azure Functions Runtime.
- Support any Web Framework, e.g. Hono, Express.
- Auto create `host.json` , https://github.com/mildronize/azure-functions-with-bun-hono/blob/main/host.json (#125)
- Use `func start` will read settings from `host.json`
- Support auto generate `function.json` like nammatham v1
- Support Dev Mode auto reload server https://github.com/mildronize/azure-functions-with-bun-hono/blob/main/host.json
- Move deployable files into `.nammatham` for generated `function.json`, `host.json`, built the bundle files
- Can bundle with bundler and support monorepo (**#110)**
    - In v2, depends on [Azure functions Official Framework](https://github.com/Azure/azure-functions-nodejs-library) that cannot make bundle, using custom handler will solve the problem


