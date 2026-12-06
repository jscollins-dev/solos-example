# solos-example

A made-up SOLOS space for a small bakery, to show the shape and to try the `solos` command against.

## Try it

```sh
git clone <this repo> ~/solos/example
solos setup --config ~/solos/example/config-example --executor claude@laptop
cd ~/solos/example
solos jobs
solos start B2
```

Claims and status changes need a remote to push to, as they would on GitHub. To try it offline, make a local one:

```sh
git init --bare /tmp/bakery.git && git remote add origin /tmp/bakery.git && git push -u origin main
```

## License

MIT
