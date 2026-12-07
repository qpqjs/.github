<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/qpqjs/quidproquo/main/assets/qpq-lockup-dark.svg">
  <img src="https://raw.githubusercontent.com/qpqjs/quidproquo/main/assets/qpq-lockup.svg" alt="quidproquo" width="380">
</picture>

<p><strong>Build web applications out of pure functions.</strong></p>

<p>Created by <a href="https://github.com/joe-coady">Joe Coady</a></p>

[Website](https://quidproquojs.com) &nbsp;·&nbsp; [Docs](https://docs.quidproquojs.com) &nbsp;·&nbsp; [Source](https://github.com/qpqjs/quidproquo) &nbsp;·&nbsp; [npm](https://www.npmjs.com/package/quidproquo)

</div>

---

quidproquo is an open source TypeScript framework. Business logic is written as generator functions called **stories**. A story never calls the clock, the database or the network directly. It describes what it wants, and the runtime decides how to do it.

The same story runs on AWS Lambda, in a Node process, in a browser, or against fixtures in a test, with no changes to the code.

```bash
npx create-qpq-app myapp
cd myapp
npm run dev
```

Everything lives in one repository: [qpqjs/quidproquo](https://github.com/qpqjs/quidproquo). Found a security problem? See the [security policy](https://github.com/qpqjs/quidproquo/security/policy).
