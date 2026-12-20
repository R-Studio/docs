# Encryption & Decryption
## File encryption & decryption
### age
*[**age**](https://github.com/FiloSottile/age) is a simple, modern and secure file encryption tool, format, and Go library.*

**Install age on Windows:** `choco install age.portable`

#### Commands
**Create Key-Pair (identity file):** `age-keygen -o keys.txt`
  -> you have to add the file in `C:\Users\<USER>\AppData\Roaming\sops\age`
**Encrypt file**: `age -r <AGE_PUBLIC_KEY> -o encrypted_file.txt.age file.txt`

**Decrypt file (shell output):** `age -d -i <AGE_PRIVATE_KEY_FILE> encrypted_file.txt.age`

**Decrypt file**: `age -d -i <AGE_PRIVATE_KEY_FILE> -o file.txt encrypted_file.txt.age`

> AGE_PRIVATE_KEY_FILE is the age identity file which contains one or more secret keys ("AGE-SECRET-KEY-1...").



### SOPS (Secret OPerationS)
*[**SOPS**](https://github.com/getsops/sops) is an editor of encrypted files that supports YAML, JSON, ENV, INI and BINARY formats and encrypts with AWS KMS, GCP KMS, Azure Key Vault, age, and PGP ([demo](https://www.youtube.com/watch?v=YTEVyLXFiq0)). There is also a [SOPS-Secret-Operator](https://github.com/isindir/sops-secrets-operator) for Kubernetes that works similarly to Bitnami's Sealed Secrets.

> SOPS can use age under the hood. So first you have to install age and create a key-pair file.

#### Commands
**Encrypt  YAML file:** `sops --encrypt --age <AGE_PUBLIC_KEY> values.yaml > values_enc.yaml`

**Decrypt YAML file:** `sops --decrypt values_enc.yaml`
  -> This only works if the age key-pair (identity file) is saved in `C:\Users\<USER>\AppData\Roaming\sops\age`

#### Encrypt only certain locations in YAML
For example you have the following file:
```yaml
this: "will not encrypted"  

nested:
  encrypt:
    name: value
    username: user  
    pw: secretPassword
```

and want to encrypt only values below `nested.encrypt`, run:

`sops --encrypt --age <AGE_PUBLIC_KEY> --encrypted-suffix='encrypt' values.yaml > values_enc.yaml`

You will get the following encrypted file:
```yaml
this: will not encrypted  

nested:  
  encrypt:  
    name: ENC[AES256_GCM,data:dWQgwBo=,iv:ibCFnLzqtkfQVGANLpuxRKAP4DKY9+nLsSlPd+4Qxew=,tag:m/HajLR2Nj3oFNhy1REKug==,type:str]  
    username: ENC[AES256_GCM,data:YwuwBg==,iv:kqagi42s9ihhZk7Dg+vyKZnwdu15gbM9q2Cjbte6RPA=,tag:Ja+5EwaepPZoJFBGB1jSYw==,type:str]  
    pw: ENC[AES256_GCM,data:UnJ6kn9LV3qYOc9ebFk=,iv:yVoKWvQPfpOio7d6dAwILahTPW9dbKILLGNu3xTw+FQ=,tag:X2/8p10OTDb2wjHScK7IBg==,type:str]
...
```



### RSA (Rivest–Shamir–Adleman)
*RSA is a public-key cryptosystem, one of the oldest, that is widely used for secure data transmission.*

#### Commands
**Generate RSA Key**
```
openssl genrsa -out key.pem 4096
openssl rsa -in key.pem -text -noout 
```

**Save Public Key in pub.pem File**
```
openssl rsa -in key.pem -pubout -out pub.pem 
openssl rsa -in pub.pem -pubin -text -noout 
```
> **IMPORTANT:** Don't share your private key `key.pem`!

**Encrypt Data**
```
echo test > file.txt 
openssl rsautl -encrypt -inkey pub.pem -pubin -in file.txt -out file.txt.enc
```

**Decrypt Data**
```
openssl rsautl -decrypt -inkey key.pem -in file.txt.enc
```

**Get RSA Private Key length**
```
openssl rsa -in key.pem -text -noout | grep "RSA Private-Key"
```