```bash
#!/bin/sh
IMAGE=library/redis
TAG=latest
BLOB=6e909acdb790c5a1989d9cfc795fda5a246ad6664bb27b5c688e2b734b2c5fad
REGISTRY=https://registry.istoreos.com
AUTH_SERVER=https://registry.istoreos.com
UA=registry-test-client/1.0/xxxxxx
COOKIE=xxx=xxx

TOKEN=$(curl -A "$UA" -H "Cookie: $COOKIE" -s "$AUTH_SERVER/token?service=registry.docker.io&scope=repository:$IMAGE:pull" | jq -r '.token')
curl -A "$UA" -H "Cookie: $COOKIE" -H 'Accept: application/vnd.docker.distribution.manifest.v2+json' -H "Authorization: Bearer $TOKEN" "$REGISTRY/v2/$IMAGE/manifests/$TAG"

curl -v -o /dev/null -H 'Range: bytes=0-8192' -A "$UA" -H "Cookie: $COOKIE" -H "Authorization: Bearer $TOKEN" "$REGISTRY/v2/$IMAGE/blobs/sha256:$BLOB"

```