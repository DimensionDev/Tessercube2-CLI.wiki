# Abstract

Tessercub2-CLI is the proper name of this software. It may also be called Tessercube directly, since it is a platform-specific implementation of the total idea of Tessercube.

Tessercube2-CLI may be accessed as command `tessercube2`, command `tessercube`, command `tc2`, or command `tc`. In this manual, `tc2` is used in examples; but `tessercube2` is recommended for power users and developers.

Tessercub2-CLI has several subcommands; each subcommand receives a series of arguments.

# Glossary

Phrase | Definition
------ | ----------
ROOT_KEY_HINT | A piece of text which may be used to address an entity who has a Root Key in the Tessercube Keyring of the user. This may include Proper Name, Nickname, Public Key Fingerprint, Partial Public Key, or Full Public Key.

# Catalog of Common Arguments

Argument | Alternative Form | Following Parameter Required | Description
-------- | ---------------- | ---------------------------- | -----------
`-r` | `--recipient` | True | Set a recipient.
`-s` | `--string` | True | Indicate that the following parameter is a literal string.
`-f` | `--file` | True | Indicate that the following parameter is the path of a file.
`-a` | `--as` | True | Indicate which key the user is operating as.
`-u` | `--uasge` | True | Indicate key usage.

# Catalog of Subcommands

## Device Management

## Identity Management

### Root Key

```
tc2 keygen
tc2 keygen-expert
tc2 key-backup
tc2 profile '{ROOT_KEY_HINT}'
    // Generate a profile payload which includes necessary agent keys
tc2 edit-key
tc2 list-contacts
tc2 import
    // Using stdin as Root Key public key payload
tc2 import -s '{STRING}'
tc2 import -f '{FILE_PATH}'
tc2 set-nickname --for '{ROOT_KEY_HINT}'
```

### Agent Key

```
tc2 create-agent --as 'Alice'
    // Interactive procedure
tc2 auth-agent --as 'Alice' --for '{PUBLIC_KEY_PAYLOAD}'
```

### Instance Key

```
tc2 login
    // Interactive instance key authorization
    // Using stdin as login request payload
tc2 login --as 'Alice' --for '{PUBLIC_KEY_PAYLOAD}' --usage '{USAGE_01}' --usage '{USAGE_02}'
```

## Encryption & Decryption

### Encryption

```
tc2 encrypt -r '{ROOT_KEY_HINT_01}' -r '{ROOT_KEY_HINT_02}'
    // Using stdin as raw message
tc2 encrypt -s '{MESSAGE_CONTENT}' -r '{ROOT_KEY_HINT_01}' -r '{ROOT_KEY_HINT_02}'
tc2 encrypt -f '{FILE_PATH}' -r '{ROOT_KEY_HINT_01}' -r '{ROOT_KEY_HINT_02}'
tc2 encrypt -s '{MESSAGE_CONTENT}' -r '{ROOT_KEY_HINT_01}' -r '{ROOT_KEY_HINT_02}' --as '{ROOT_KEY_HINT_ME}'
    // Attach signature
```

Note: Here `tc2 encrypt` can be invoked as `tc2 e` as well.

## Signature & Verification

```
tc2 sign -s '{MESSAGE_CONTENT}' --as '{ROOT_KEY_HINT_ME}'
tc2 sign -s '{MESSAGE_CONTENT}' --as '{ROOT_KEY_HINT_ME}' --clear
    // Similar to `gpg --clear-sign`
```

## Interpretation

```
tc interpret -s '{MESSAGE_PAYLOAD}'
tc interpret -f '{FILE_PATH}'
tc interpret
    // Using stdin as message payload
```

Note: Here `tc2 interpret` can be invoked as `tc2 i` as well.

# Device Management

# Identity Management

# Encryption

# Signature

## Basic Sign

## File Sign

## Clear Sign

# Interpretation

## Verification

# See Also

- None.