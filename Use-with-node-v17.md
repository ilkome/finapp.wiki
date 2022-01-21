Change 
```bash
"cross-env NUXT_HOST=0.0.0.0 nuxi dev"
```
to
```bash
cross-env NUXT_HOST=0.0.0.0 NODE_OPTIONS=--openssl-legacy-provider nuxi dev
```

in `package.json`