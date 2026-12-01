Hosted feature flags, built on [OpenFeature](https://openfeature.dev). Create a flag in the dashboard and read it in
your app through the Satee provider for your language.

```ts
await OpenFeature.setProviderAndWait(new SateeProvider({ sdkKey: process.env.SATEE_SDK_KEY }));
const client = OpenFeature.getClient();

if (await client.getBooleanValue("new-checkout", false)) {
  // new code path
}
```

Satee is in public alpha and open to anyone with a GitHub account.

- [Sign in with GitHub](https://app.satee.dev) and create your first flag
- [See the providers and setup guides](https://satee.dev/docs/)
- Questions and feedback: support@satee.dev
