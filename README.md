<picture>
  <source media="(prefers-color-scheme: dark)" srcset="art/banner-dark.svg">
  <img src="art/banner-light.svg" width="100%" alt="Mado server list. A building with 256 windows, some of them lit.">
</picture>

### One file tells Mado where its server is.

It's called [`list`](list), and it lives here so that if the server ever moves or disappears, Mado
finds its way by itself.

```
{"issuedAt":…,"number":…,"servers":["…"]}   where to go
▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒   proof it's real, 64 bytes
```

### Editing it does nothing.

Every list is signed with a key that's kept offline. Mado ignores a list if even one character has
changed, or if its number is lower than the last one it saw. It can't be faked.

### The windows are the key.

Mado verifies each list with this public key.

```
YLWoahFIO4We8YAPO2PZ/5Q1UoJLmt3btBrWED2yNXE=
```

Each window in the banner represents one bit of the key. Read left to right, starting with the top
row. A lit window is 1 and a dark window is 0.

<details>
<summary><b>Check the list yourself</b></summary>

<br>

You'll need OpenSSL 3. On macOS, run `brew install openssl@3`, then use
`$(brew --prefix openssl@3)/bin/openssl` instead of `openssl` in the last command.

```sh
curl -sO https://madoapp.github.io/server-list/list

cat > mado.pem <<END
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAYLWoahFIO4We8YAPO2PZ/5Q1UoJLmt3btBrWED2yNXE=
-----END PUBLIC KEY-----
END

tail -c 64 list > signature
{ printf 'mado2/server-list\0'
  head -c $(($(wc -c < list) - 64)) list; } > signed

openssl pkeyutl -verify -pubin -inkey mado.pem \
  -rawin -in signed -sigfile signature
```

</details>
