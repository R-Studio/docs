# Certificates
## File Extensions
### Common
- `.pem` stands for [PEM, Privacy Enhanced Mail](https://www.rfc-editor.org/rfc/rfc7468); it simply indicates a base64 encoding with header and footer lines. Mail traditionally only handles text, not binary which most cryptographic data is, so some kind of encoding is required to make the contents part of a mail message itself (rather than an encoded attachment). The contents of the PEM are detailed in the header and footer line - `.pem` itself doesn't specify a data type - just like `.xml` and `.html` do not specify the contents of a file, they just specify a specific _encoding_.
- `.key` can be any kind of key, but usually it is the private key - OpenSSL can wrap private keys for all algorithms (RSA, DSA, EC) in a generic and standard PKCS#8 structure, but it also supports a separate 'legacy' structure for each algorithm, and both are still widely used even though the documentation has marked PKCS#8 as superior for almost 20 years; both can be stored as DER (binary) or PEM encoded, and both PEM and PKCS#8 DER can protect the key with password-based encryption or be left unencrypted.
- `.csr` or `.req` or sometimes `.p10` stands for Certificate Signing Request as defined in [PKCS#10](https://www.rfc-editor.org/rfc/rfc2986); it contains information such as the public key and common name required by a Certificate Authority to create and sign a certificate for the requester, the encoding could be PEM or DER (which is a binary encoding of an ASN.1 specified structure).
- `.crt` or `.cer` stands simply for certificate, usually an [X509v3](https://www.rfc-editor.org/rfc/rfc5280) certificate, again the encoding could be PEM or DER; a certificate _contains_ the public key, but it contains much more information (most importantly the signature by the Certificate Authority over the data and public key, of course).

### Others
- `.p8`, `.pkcs8` are private keys. PKCS#8 defines a way to encrypt private keys using e.g. a password. However, quite often, only the _inner_ unencrypted PKCS#8 structure is used instead (which just defines the type of key). The inner structure can then e.g. contain a PKCS#1 formatted private key for RSA or a SEC1 one for Elliptic Curves.    
- `.p12` or `.pfx` is a [PKCS#12](https://www.rfc-editor.org/rfc/rfc7292) defined key store, commonly password protected. It can contain trusted certificates, private key(s) and their certificate chain(s), but also other information such as secret keys and (very uncommonly) other personal information; `.p12` is usually binary / DER encoded. PKCS#12 has lots of options plus extensions (i.e. attribute OIDs) with varying support, so it is not safe to assume that every P12 file will work in anything that uses (some) P12 files.
- `.crl` is a Certificate Revocation List which is defined within the [X.509v3](https://www.rfc-editor.org/rfc/rfc5280) certificate specifications, and this is usually DER encoded as well.
- `.p7b` or `.p7c` is a specialized kind of [PKCS#7/CMS](https://www.rfc-editor.org/rfc/rfc5652#section-5) message: a SignedData that doesn't contain data and isn't signed, and is used only to as a way to conveniently handle a group of certificates and/or CRLs. In particular it is often used as a way to handle the certificates which make up a 'chain' or 'bundle' as a single, well-defined unit. Other kinds of PKCS#7/CMS messages exist but are less used, and may have extensions like `.p7` or `.p7m`, except that _detached_ signatures, as a special case, are usually `.p7s`. In addition _S/MIME_ is layered on top of CMS: S/MIME messages are really CMS messages wrapped in MIME format, and as such are usually identified by the MIME-type (aka media-type) _in_ the message not by a file extension.

### Proprietary
- `.jks` stands for Java Key Store. It can be used to store private keys with their certificate chains (root CA, intermediate CA's, leaf certificates or just a single self-signed certificate), certificates of other parties (usually but not necessarily CAs) to form a trust store, or both. The JKS format (like the Java `KeyStore` API) is technically agnostic and can use any type of certificate for which the installed crypto-providers offer a `CertificateFactory` object, but in practice the only `CertificateFactory` implemented is X.509 (or PKIX) and the main applications in Java for keystores - code signing, S/MIME, XML/SOAP, and SSL/TLS - use only X.509. `.jks` key stores are password protected, using a proprietary (and weak) cipher Sun created back during the munitions-list era, but they have been deprecated since 2017 [in favor of PKCS#12](https://bugs.openjdk.java.net/browse/JDK-8178828) with [transitional support](https://openjdk.java.net/jeps/166).

*[Source](https://crypto.stackexchange.com/questions/43697/what-are-the-differences-between-pem-csr-key-crt-and-other-such-file-exte)*



## OpenSSL Commands

Show all certificate's of an endpoint (see `Certificate chain`): `openssl s_client -showcerts -connect <URL>:<PORT>`  
Get certification thumbprint: `openssl s_client -connect <URL>:<PORT> < /dev/null 2>/dev/null | openssl x509 -fingerprint -noout -in /dev/stdin`

Get certification chain: `openssl s_client -showcerts -connect <URL>:<PORT> </dev/null 2>/dev/null | openssl x509 -outform PEM > cert_chain.pem`

Check endpoint with CA-File: `openssl s_client -connect <HOSTNAME>:<PORT> -CAfile`

---
## Scripts

### Search Certificate Fingerprint in all Kubernetes TLS Secrets

Run following script: `./find-cert.sh "SHA256 Fingerprint=BB:CC:DD:EE:FF..."`

```bash
#!/bin/bash

# Check if a fingerprint argument was provided
if [[ -z "$1" ]]; then
    echo "Error: No fingerprint provided."
    echo "Usage: $0 <fingerprint>"
    echo "Example: $0 \"B3:1C:18:E0...\""
    exit 1
fi

TARGET_FP="$1"
# Normalize target fingerprint (uppercase, strip spaces, colons, and 'SHA256FINGERPRINT=')
TARGET_NORM=$(echo "$TARGET_FP" | tr -d '[:space:]:' | tr 'a-z' 'A-Z' | sed 's/SHA256FINGERPRINT=//')

echo "Searching across all namespaces for fingerprint: $TARGET_NORM"
echo "------------------------------------------------------------"

# Fetch all TLS secrets and iterate through them
kubectl get secrets -A --field-selector type=kubernetes.io/tls -o json | \
jq -r '.items[] | "\(.metadata.namespace) \(.metadata.name) \(.data["tls.crt"])"' | \
while read -r ns name cert_b64; do
    
    # Safely skip if tls.crt is missing or null using double brackets
    if [[ "$cert_b64" == "null" ]] || [[ -z "$cert_b64" ]]; then
        continue
    fi

    # Decode, split the chain by BEGIN/END tags, and fingerprint EACH certificate
    FPs=$(echo "$cert_b64" | base64 --decode 2>/dev/null | awk -v cmd="openssl x509 -noout -fingerprint -sha256 2>/dev/null" '
        /BEGIN CERTIFICATE/ { cert="" }
        { cert = cert $0 "\n" }
        /END CERTIFICATE/ { printf "%s", cert | cmd; close(cmd) }
    ')
    
    # Normalize ALL found fingerprints (strips newlines, mashing them into one string)
    FP_NORM=$(echo "$FPs" | tr -d '[:space:]:' | tr 'a-z' 'A-Z' | sed 's/SHA256FINGERPRINT=//g')

    # Substring match: Check if our target fingerprint exists anywhere in the chain's fingerprints
    if [[ "$FP_NORM" == *"$TARGET_NORM"* ]] && [[ -n "$TARGET_NORM" ]]; then
        echo "✅ MATCH FOUND -> Namespace: $ns | Secret: $name"
    fi
done

echo "------------------------------------------------------------"
echo "Search complete."
```

### Search Certificate Subject Alternative Name in all Kubernetes TLS Secrets

Run following script: `./find-cert-san.sh "*.example.com"`

```bash
#!/bin/bash

# Check if a SAN argument was provided
if [[ -z "$1" ]]; then
    echo "Error: No Subject Alternative Name (domain) provided."
    echo "Usage: $0 <domain-name>"
    echo "Example: $0 \"example.com\""
    echo "Example: $0 \"*.api.mycompany.com\""
    exit 1
fi

# 1. Take the target SAN and lowercase it for case-insensitive matching
TARGET_SAN=$(echo "$1" | tr 'A-Z' 'a-z')

echo "Searching across all namespaces for SAN containing: $TARGET_SAN"
echo "------------------------------------------------------------"

# 2. Fetch all TLS secrets and iterate through them
kubectl get secrets -A --field-selector type=kubernetes.io/tls -o json | \
jq -r '.items[] | "\(.metadata.namespace) \(.metadata.name) \(.data["tls.crt"])"' | \
while read -r ns name cert_b64; do
    
    # Safely skip if tls.crt is missing or null
    if [[ "$cert_b64" == "null" ]] || [[ -z "$cert_b64" ]]; then
        continue
    fi

    # 3. Decode, split the chain, and extract the SAN from EACH certificate
    # Using '-ext subjectAltName' to pull the SAN block
    SANS=$(echo "$cert_b64" | base64 --decode 2>/dev/null | awk -v cmd="openssl x509 -noout -ext subjectAltName 2>/dev/null" '
        /BEGIN CERTIFICATE/ { cert="" }
        { cert = cert $0 "\n" }
        /END CERTIFICATE/ { printf "%s", cert | cmd; close(cmd) }
    ')
    
    # Lowercase the output for safe matching
    SANS_LOWER=$(echo "$SANS" | tr 'A-Z' 'a-z')

    # 4. Substring match: Check if our target domain exists in the SAN list
    if [[ "$SANS_LOWER" == *"$TARGET_SAN"* ]] && [[ -n "$TARGET_SAN" ]]; then
        echo "✅ MATCH FOUND -> Namespace: $ns | Secret: $name"
    fi
done

echo "------------------------------------------------------------"
echo "Search complete."
```