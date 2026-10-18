# Third-Party Notices

RiCo uses the open-source software and assets listed below. Each item remains under its own license. We thank their authors and contributors.

Versions are those installed from `web/package.json` at the time of writing. The license text of each package ships in its own `LICENSE` file inside `node_modules`.

## Libraries shipped with the app

| Package | Version | License | Copyright |
|---|---|---|---|
| [react](https://github.com/facebook/react) | 19.3.0 | MIT | Meta Platforms, Inc. and affiliates |
| [react-router-dom](https://github.com/remix-run/react-router) | 7.18.4 | MIT | React Training LLC 2015-2019 |
| [@supabase/supabase-js](https://github.com/supabase/supabase-js) | 2.117.3 | MIT | Supabase |
| [@sentry/react](https://github.com/getsentry/sentry-javascript) | 11.7.0 | MIT | Functional Software, Inc. dba Sentry |
| [liquidjs](https://github.com/harttle/liquidjs) | 10.30.0 | MIT | Jun Yang |

## Build and test tools

These are used to build and test RiCo and are not part of what visitors download.

| Package | Version | License |
|---|---|---|
| [vite](https://github.com/vitejs/vite) | 8.3.4 | MIT |
| [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react) | 6.1.2 | MIT |
| [@sentry/vite-plugin](https://github.com/getsentry/sentry-javascript-bundler-plugins) | 5.4.1 | MIT |
| [vitest](https://github.com/vitest-dev/vitest) | 5.0.4 | MIT |
| [tsx](https://github.com/privatenumber/tsx) | 4.23.15 | MIT |
| [TypeScript](https://github.com/microsoft/TypeScript) | 7.0.2 | Apache-2.0 |
| [@types/node](https://github.com/DefinitelyTyped/DefinitelyTyped), [@types/react](https://github.com/DefinitelyTyped/DefinitelyTyped), [@types/react-dom](https://github.com/DefinitelyTyped/DefinitelyTyped) | see `package.json` | MIT |

Transitive dependencies are not listed here. To list them with their licenses, run `npx license-checker --production` in `web/`.

## Assets loaded from a CDN

RiCo loads these from public CDNs. They are not bundled in this repository.

| Asset | Where it is used | License |
|---|---|---|
| [Pretendard](https://github.com/orioncactus/pretendard) v1.3.9 | The app, and the homepage and CV you publish | SIL Open Font License 1.1 |
| [Bootstrap](https://github.com/twbs/bootstrap) 5.3.8 (CSS) | The homepage and CV you publish | MIT |
| [Font Awesome Free](https://fontawesome.com/license/free) 6.5.0 | The homepage and CV you publish | Icons: CC BY 4.0. Fonts: SIL OFL 1.1. Code: MIT |

Font Awesome Free icons are by Fonticons, Inc., licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Pretendard is by Kil Hyung-jin and contributors, licensed under the [SIL OFL 1.1](https://openfontlicense.org/).

The homepage and CV you publish to GitHub Pages link to these CDN files. Anyone who forks a published page should keep these notices.

## Services

These are hosted services, not open-source code in this repository. They have their own terms.

- [Supabase](https://supabase.com): database and sign-in
- [Vercel](https://vercel.com): hosting and API functions
- [OpenRouter](https://openrouter.ai): AI feedback requests
- [Resend](https://resend.com): error report emails
- [Sentry](https://sentry.io): error tracking
- [Umami](https://umami.is): anonymous page statistics

## The MIT License

Most packages above use the MIT License. The standard text is:

```
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

Each package's copyright line is in the table above and in its own `LICENSE` file.

## Other licenses

- **Apache License 2.0** (TypeScript): <https://www.apache.org/licenses/LICENSE-2.0>
- **SIL Open Font License 1.1** (Pretendard, Font Awesome fonts): <https://openfontlicense.org/>
- **CC BY 4.0** (Font Awesome icons): <https://creativecommons.org/licenses/by/4.0/>
