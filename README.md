# `compare-ssh-fingerprint`

> *Compares an SSH key's fingerprint (public or private key) against a fingerprint file*

---

## Usage

### Shorthand


If the following 3 conditions are true, uou can use the shorthand

1. The two files have a`.fingerprint` a `.pub` extension
2. They are in the same directory
3. They have the same filename (minus extension)

```
compare-ssh-fingerprint ed25519
```

The above example looks for `ed25519.fingerprint` and `ed25519.pub`:

#### Longhand

If the above 3 conditios don't apply, you can use yge longhand form.

```
compare-ssh-fingerprint ed25519.fingerprint ed25519.pub
```

With the longnhand example you can compare keys and fingerprints of different names or that are in different directories.


## Results


When you compate a fingerprint to a key file you'll get 1 of 2 results back.


### Match

If the hash and the ssh key match you'll see somethinf like the following:

```
✅  `<key>.fingerprint` and `<key>.pub` Match!
```

### Not a match

If the key and fingerprint do not match you'll see something like:

```
❌ NOT A MATCH!

<fingerprint file>

DOES NOT MATCH WITH

<ssh key>

You should be careful trusting these keys!

Key Fingerprint Output:

256 SHA256:<gobly gook sha hash> <Key comment>

Fingerprint File Contents:

256 SHA256:<gobly gook sha hash> <Key comment>
```


### Options

- `-h`, `--help` - Show this message and exit
- `-v`, `--version` - Display semantic version number and last modification date

---

<3rents