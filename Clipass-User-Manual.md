# Abstract

# Usages

## Set Password

```
clipass set github
clipass s github
```

Set operation will fail if a password has already occupied the name. If you want to overwrite, use `set-sudo` instead.

## Generate Password

```
clipass gen github
clipass g github
```

## Copy Password

```
clipass copy github
clipass c github
```

## Delete Password

```
clipass rm github
```

## Set TBOTP (Not Implemented Yet)

```
clipass set-otp github 'otpauth://totp/Example:alice@google.com?secret=JBSWY3DPEHPK3PXP&issuer=Example'
clipass so github 'otpauth://totp/Example:alice@google.com?secret=JBSWY3DPEHPK3PXP&issuer=Example'
```

Set operation will fail if a TBOPT has already occupied the name. If you want to overwrite, use `set-sudo` instead.

## Copy TBOTP (Not Implemented Yet)

```
clipass otp github
clipass co github
```

## Export TBOTP Secret (Not Implemented Yet)

```
clipass export-otp github
clipass eo github
```

## Delete TBOTP (Not Implemented Yet)

```
clipass delete-tbotp github
```

## Export Data (Not Implemented Yet)

```
clipass export-data
```