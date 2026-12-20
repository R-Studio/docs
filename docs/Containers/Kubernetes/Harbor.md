# Harbor

## Migrate from Harbor instance to another Harbor instance

### Decrypt Credentials of configured remote Registries

The following script and commands are useful to decrypt the credentials which are configured in your Harbor instance (for example to migrate to another Harbor instance):

Save the following Python script as `harbor-decrypt.py`:

```python
#!/usr/bin/env python3
"""Decrypt Harbor <enc-v1> values (registry.access_secret and friends).

Usage:
    harbor-decrypt.py -k /data/secret/keys/secretkey '<enc-v1>Base64...'
    harbor-decrypt.py -k aBcD1234eFgH5678 '<enc-v1>Base64...'
    HARBOR_SECRET_KEY=aBcD1234eFgH5678 harbor-decrypt.py '<enc-v1>Base64...'

    docker exec harbor-db psql -U postgres -d registry -At -F'|' \
        -c 'select name, access_key, access_secret from registry' \
      | harbor-decrypt.py -k /data/secret/keys/secretkey

-k takes either the key file or the key itself; use -f to force the file
reading if a key ever collides with a filename.

Harbor stores the value as AES-CFB128 ciphertext: a random 16-byte IV followed
by the encrypted bytes, base64-encoded, prefixed with the literal '<enc-v1>'.
The AES key is the raw content of the secret key file, used verbatim.

Very old rows may have no '<enc-v1>' header and be plain base64. Those are only
decoded when passed as an argument -- in stdin mode a header-less value is
indistinguishable from an ordinary column, so lines are passed through as-is.
"""

import argparse
import base64
import os
import re
import sys

from cryptography.hazmat.primitives.ciphers import Cipher, algorithms

try:  # CFB moved to 'decrepit' in cryptography 43+, removed from the old path in 49
    from cryptography.hazmat.decrepit.ciphers.modes import CFB
except ImportError:
    from cryptography.hazmat.primitives.ciphers.modes import CFB

HEADER = "<enc-v1>"
BLOB = re.compile(r"<enc-v1>[A-Za-z0-9+/=]+")
VALID_KEY_SIZES = (16, 24, 32)


def decrypt(blob, key):
    if not blob.startswith(HEADER):
        # Values written before the v1 header was introduced are plain base64.
        plain = base64.b64decode(blob)
    else:
        data = base64.b64decode(blob[len(HEADER):])
        if len(data) < 16:
            raise ValueError("ciphertext too short")
        iv, ciphertext = data[:16], data[16:]
        dec = Cipher(algorithms.AES(key), CFB(iv)).decryptor()
        plain = dec.update(ciphertext) + dec.finalize()

    text = plain.decode("utf-8", "replace")
    # CFB is unauthenticated: a wrong key still "decrypts", just to random bytes.
    # Undecodable bytes are the only cheap signal that the key does not match.
    if "\ufffd" in text:
        print("warning: output is not valid UTF-8, the secret key is probably wrong",
              file=sys.stderr)
    return text


def check_key(key, source):
    """Harbor uses the key bytes verbatim, so only AES key lengths are valid."""
    if len(key) in VALID_KEY_SIZES:
        return key
    # A trailing newline is the usual damage from copy-pasting or 'echo > file'.
    stripped = key.strip()
    if len(stripped) in VALID_KEY_SIZES:
        return stripped
    sys.exit(
        f"{source}: key is {len(key)} bytes, expected 16 (AES-128). "
        "Copy Harbor's secretkey byte-for-byte, without a trailing newline."
    )


def read_key_file(path):
    try:
        with open(path, "rb") as fh:
            return check_key(fh.read(), path)
    except OSError as exc:
        sys.exit(f"cannot read {path}: {exc.strerror}")


def resolve_key(args):
    if args.key_file is not None:
        return read_key_file(args.key_file)
    if args.key is not None:
        # Accept both spellings: a path to the secretkey file, or the key itself.
        if os.path.isfile(args.key):
            return read_key_file(args.key)
        return check_key(args.key.encode(), "--key")
    env = os.environ.get("HARBOR_SECRET_KEY")
    if env:
        return check_key(env.encode(), "HARBOR_SECRET_KEY")
    sys.exit("no secret key given; use -k, -f or HARBOR_SECRET_KEY (see --help)")


def main():
    ap = argparse.ArgumentParser(
        description="Decrypt Harbor <enc-v1> secrets.",
        epilog="A key passed literally with -k is visible in your shell history "
               "and in 'ps' output; prefer the key file on shared machines.",
    )
    src = ap.add_mutually_exclusive_group()
    src.add_argument("-k", "--key", metavar="KEY|PATH",
                     help="the secret key itself, or the file holding it "
                          "(e.g. /data/secret/keys/secretkey)")
    src.add_argument("-f", "--key-file", metavar="PATH",
                     help="the file holding the secret key; unlike -k this is "
                          "never interpreted as a literal key")
    ap.add_argument("-r", "--repr", action="store_true",
                    help="quote the output so trailing spaces, newlines and "
                         "non-printable characters are visible")
    ap.add_argument("blobs", nargs="*", metavar="CIPHERTEXT",
                    help="values to decrypt; if omitted, read them from stdin")
    args = ap.parse_args()

    key = resolve_key(args)
    show = repr if args.repr else str

    if args.blobs:
        for blob in args.blobs:
            print(show(decrypt(blob.strip(), key)))
        return

    # Stdin mode: replace every blob found in a line, so you can pipe raw psql
    # output through and keep the surrounding columns for context.
    for line in sys.stdin:
        line = line.rstrip("\n")
        if BLOB.search(line):
            print(BLOB.sub(lambda m: show(decrypt(m.group(0), key)), line))
        elif line.strip():
            print(line)


if __name__ == "__main__":
    main()
```


```bash
# query in the pod, decrypt locally
kubectl -n <HARBOR_NAMESPACE> exec sts/harbor-database -- \
  psql -U postgres -d registry -At -F'|' \
  -c "select id, name, type, url, credential_type, access_key, access_secret from registry" \
  | ./harbor-decrypt.py -k <HARBOR_SECRET_KEY>
```


### Copy Artifacts between Harbor instances

#### Prerequisites

- [Skopeo](https://github.com/podman-container-tools/skopeo) installed.

```bash
#!/usr/bin/env bash
# Copy container images between Harbor instances — one repository or a whole project.
#
# Single repository:
#   ./harbor-copy-repo.sh old.harbor.example.com/library/nginx \
#                         new.harbor.example.com/library/nginx
#
# Whole project (every repository inside):
#   ./harbor-copy-repo.sh old.harbor.example.com/library \
#                         new.harbor.example.com/library
#
# Credentials come from the environment so they never reach argv or history:
#   SRC_USER / SRC_PASS   account on the source Harbor (needs pull)
#   DST_USER / DST_PASS   account on the target Harbor (needs push)
# Anything unset is prompted for interactively.
#
# Public registries:
#   -A   anonymous pull on the source (public project)
#   -B   anonymous push on the destination (public project; Harbor usually still
#        requires an account to push — use only when your instance allows it)
#   -A -B   public source to public destination
#
# The destination project must already exist — Harbor does not create projects on push.

set -euo pipefail

FILTER=''
DRYRUN=0
INSECURE=0
SKIP_EXISTING=0
PRESERVE_DIGESTS=1
ANON_SRC=0
ANON_DST=0
PROJECT_MODE=0

usage() {
    sed -n '2,24p' "$0" | sed 's/^# \?//'
    cat <<'EOF'

Options:
  -A         source is public, pull anonymously (no source credentials)
  -B         destination is public, push anonymously (no destination credentials)
  -t REGEX   only copy tags matching REGEX
  -s         skip tags that already exist on the target
  -n         dry run, list what would be copied
  -k         do not verify TLS on either side
  -D         allow digests to change (drops --preserve-digests)
  -h         show this help
EOF
}

while getopts ':t:ABsnkDh' opt; do
    case "$opt" in
        t) FILTER=$OPTARG ;;
        A) ANON_SRC=1 ;;
        B) ANON_DST=1 ;;
        s) SKIP_EXISTING=1 ;;
        n) DRYRUN=1 ;;
        k) INSECURE=1 ;;
        D) PRESERVE_DIGESTS=0 ;;
        h) usage; exit 0 ;;
        :) echo "option -$OPTARG needs an argument" >&2; exit 2 ;;
        \?) echo "unknown option -$OPTARG" >&2; exit 2 ;;
    esac
done
shift $((OPTIND - 1))

[ $# -eq 2 ] || { usage >&2; exit 2; }
SRC=${1%/}
DST=${2%/}

command -v skopeo >/dev/null || {
    echo "skopeo is required (pacman -S skopeo / apt install skopeo)" >&2
    exit 1
}
command -v curl >/dev/null || {
    echo "curl is required for project listing" >&2
    exit 1
}
command -v python3 >/dev/null || {
    echo "python3 is required" >&2
    exit 1
}

slash_count() { tr -cd / <<<"$1" | wc -c; }

src_slashes=$(slash_count "$SRC")
dst_slashes=$(slash_count "$DST")
if [ "$src_slashes" -eq 1 ] && [ "$dst_slashes" -eq 1 ]; then
    PROJECT_MODE=1
elif [ "$src_slashes" -ge 2 ] && [ "$dst_slashes" -ge 2 ]; then
    PROJECT_MODE=0
else
    echo "source and destination must both be a project (registry/project)" >&2
    echo "or both a repository (registry/project/repository)" >&2
    exit 2
fi

SRC_REGISTRY=${SRC%%/*}
DST_REGISTRY=${DST%%/*}
SRC_PROJECT=${SRC#*/}
DST_PROJECT=${DST#*/}

ask() { # ask VARNAME PROMPT [silent]
    local -n ref=$1
    [ -n "${ref:-}" ] && return
    [ -r /dev/tty ] || {
        echo "$1 is unset and there is no terminal to prompt on" >&2
        exit 2
    }
    if [ "${3:-}" = silent ]; then
        read -rsp "$2: " ref </dev/tty; echo
    else
        read -rp "$2: " ref </dev/tty
    fi
}

if [ "$ANON_SRC" -eq 0 ]; then
    ask SRC_USER "username on $SRC_REGISTRY"
    ask SRC_PASS "password on $SRC_REGISTRY" silent
fi
if [ "$ANON_DST" -eq 0 ]; then
    ask DST_USER "username on $DST_REGISTRY"
    ask DST_PASS "password on $DST_REGISTRY" silent
fi

AUTHFILE=$(mktemp)
trap 'rm -f "$AUTHFILE"' EXIT
printf '{"auths":{}}' > "$AUTHFILE"

TLS=()
SKOPEO_TLS=()
[ "$INSECURE" -eq 1 ] && TLS=(-k) && SKOPEO_TLS=(--tls-verify=false)

if [ "$ANON_SRC" -eq 0 ]; then
    printf '%s' "$SRC_PASS" | skopeo login "${SKOPEO_TLS[@]}" --authfile "$AUTHFILE" \
        --username "$SRC_USER" --password-stdin "$SRC_REGISTRY" >/dev/null
fi
if [ "$ANON_DST" -eq 0 ]; then
    printf '%s' "$DST_PASS" | skopeo login "${SKOPEO_TLS[@]}" --authfile "$AUTHFILE" \
        --username "$DST_USER" --password-stdin "$DST_REGISTRY" >/dev/null
fi

COPY=(skopeo copy --all --retry-times 3 --authfile "$AUTHFILE")
[ "$PRESERVE_DIGESTS" -eq 1 ] && COPY+=(--preserve-digests)
[ "$INSECURE" -eq 1 ] && COPY+=(--src-tls-verify=false --dest-tls-verify=false)

# List repositories in a Harbor project via the REST API (paginated).
# Repo names are printed to stdout, one per line.
harbor_list_repos() {
    local registry=$1 project=$2 anon=$3
    local page=1 page_size=100
    local auth=() url json enc
    local -a page_repos

    if [ "$anon" -eq 0 ]; then
        auth=(-u "${SRC_USER}:${SRC_PASS}")
    fi

    enc=$(python3 -c "import urllib.parse,sys; print(urllib.parse.quote(sys.argv[1], safe=''))" "$project")

    while true; do
        url="https://${registry}/api/v2.0/projects/${enc}/repositories?page=${page}&page_size=${page_size}"
        if ! json=$(curl "${TLS[@]}" -fsS "${auth[@]}" "$url"); then
            echo "Harbor API request failed: GET $url" >&2
            if [ "$anon" -eq 1 ]; then
                echo "hint: if the project is not public, drop -A and set SRC_USER/SRC_PASS" >&2
            else
                echo "hint: check hostname, credentials, and that project '$project' exists" >&2
            fi
            return 1
        fi

        mapfile -t page_repos < <(
            printf '%s' "$json" | python3 -c '
import json, sys
data = json.load(sys.stdin)
if not isinstance(data, list):
    print("unexpected API response (expected a JSON array)", file=sys.stderr)
    sys.exit(1)
for item in data:
    print(item["name"])
'
        )

        if [ "${#page_repos[@]}" -eq 0 ]; then
            break
        fi
        printf '%s\n' "${page_repos[@]}"
        if [ "${#page_repos[@]}" -lt "$page_size" ]; then
            break
        fi
        page=$((page + 1))
    done
}

harbor_project_exists() {
    local registry=$1 project=$2 anon=$3
    local auth=() enc
    if [ "$anon" -eq 0 ]; then
        auth=(-u "${SRC_USER}:${SRC_PASS}")
    fi
    enc=$(python3 -c "import urllib.parse,sys; print(urllib.parse.quote(sys.argv[1], safe=''))" "$project")
    curl "${TLS[@]}" -fsS "${auth[@]}" \
        "https://${registry}/api/v2.0/projects/${enc}" >/dev/null 2>&1
}

# Copy every tag of one repository.
copy_repo() {
    local src=$1 dst=$2
    local tags_json copied=0 skipped=0
    local -a failed=()

    tags_json=$(skopeo list-tags "${SKOPEO_TLS[@]}" --authfile "$AUTHFILE" "docker://$src")
    mapfile -t TAGS < <(
        printf '%s' "$tags_json" \
          | python3 -c 'import json,sys; print("\n".join(json.load(sys.stdin)["Tags"]))'
    )

    if [ "${#TAGS[@]}" -eq 0 ]; then
        echo "  (no tags in $src, skipping)"
        return 0
    fi

    local tags=("${TAGS[@]}")
    if [ -n "$FILTER" ]; then
        mapfile -t tags < <(printf '%s\n' "${tags[@]}" | grep -E -- "$FILTER" || true)
    fi
    if [ "${#tags[@]}" -eq 0 ]; then
        echo "  (no tags match /$FILTER/ in $src, skipping)"
        return 0
    fi

    echo "  copying ${#tags[@]} tag(s): $src -> $dst"

    for tag in "${tags[@]}"; do
        if [ "$DRYRUN" -eq 1 ]; then
            echo "  would copy $src:$tag"
            continue
        fi
        if [ "$SKIP_EXISTING" -eq 1 ] && skopeo inspect "${SKOPEO_TLS[@]}" \
                --authfile "$AUTHFILE" "docker://$dst:$tag" >/dev/null 2>&1; then
            echo "  skip   $tag (already on target)"
            skipped=$((skipped + 1))
            continue
        fi
        echo "  copy   $tag"
        if "${COPY[@]}" "docker://$src:$tag" "docker://$dst:$tag" >/dev/null; then
            copied=$((copied + 1))
        else
            echo "  FAILED $tag" >&2
            failed+=("$tag")
        fi
    done

    if [ "$DRYRUN" -eq 1 ]; then
        return 0
    fi

    echo "  done: copied $copied, skipped $skipped, failed ${#failed[@]}"
    if [ "${#failed[@]}" -gt 0 ]; then
        printf '  failed tags: %s\n' "${failed[*]}" >&2
        return 1
    fi
}

total_repos=0
total_failed=0
FAILED_REPOS=()

if [ "$PROJECT_MODE" -eq 1 ]; then
    echo "listing repositories in project $SRC_PROJECT on $SRC_REGISTRY"
    if ! mapfile -t REPOS < <(harbor_list_repos "$SRC_REGISTRY" "$SRC_PROJECT" "$ANON_SRC"); then
        exit 1
    fi

    if [ "${#REPOS[@]}" -eq 0 ]; then
        if harbor_project_exists "$SRC_REGISTRY" "$SRC_PROJECT" "$ANON_SRC"; then
            echo "project '$SRC_PROJECT' exists but has no repositories"
        else
            echo "project '$SRC_PROJECT' was not found or is not accessible" >&2
            echo "check the project name and whether you need credentials (drop -A if not public)" >&2
            exit 1
        fi
        exit 0
    fi

    echo "found ${#REPOS[@]} repositor(ies) in $SRC_PROJECT"
    prefix="${SRC_PROJECT}/"

    for full_name in "${REPOS[@]}"; do
        if [[ "$full_name" != "$prefix"* ]]; then
            echo "warning: unexpected repo name '$full_name', skipping" >&2
            continue
        fi
        suffix=${full_name#"$prefix"}
        src_repo="${SRC_REGISTRY}/${full_name}"
        dst_repo="${DST_REGISTRY}/${DST_PROJECT}/${suffix}"

        echo "[$((total_repos + 1))/${#REPOS[@]}] $full_name"
        total_repos=$((total_repos + 1))
        if ! copy_repo "$src_repo" "$dst_repo"; then
            total_failed=$((total_failed + 1))
            FAILED_REPOS+=("$full_name")
        fi
    done

    [ "$DRYRUN" -eq 1 ] && exit 0

    echo "project summary: ${#REPOS[@]} repo(s), $total_failed failed"
    if [ "$total_failed" -gt 0 ]; then
        printf 'failed repos: %s\n' "${FAILED_REPOS[*]}" >&2
        echo "check that project '$DST_PROJECT' exists on $DST_REGISTRY" >&2
        if [ "$ANON_DST" -eq 0 ]; then
            echo "and that $DST_USER may push to it" >&2
        fi
        exit 1
    fi
else
    echo "copying repository $SRC -> $DST"
    total_repos=1
    if ! copy_repo "$SRC" "$DST"; then
        echo "copy failed" >&2
        echo "check that project '$(cut -d/ -f2 <<<"$DST")' exists on $DST_REGISTRY" >&2
        if [ "$ANON_DST" -eq 0 ]; then
            echo "and that $DST_USER may push to it" >&2
        fi
        exit 1
    fi
fi

```