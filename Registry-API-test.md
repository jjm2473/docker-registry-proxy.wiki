```bash
#!/bin/sh
IMAGE=library/alpine
TAG=latest
MANIFEST=sha256:24bb3511a0db7b5114a4aee033c65a8a4148f39b7b80a398e548546db967a36f
BLOB=6b59a28fa20117e6048ad0616b8d8c901877ef15ff4c7f18db04e4f01f43bc39
REGISTRY=https://registry-1.docker.io
AUTH_SERVER=https://auth.docker.io/token
AUTH_SERVICE=registry.docker.io
UA=docker/20.10.7

echo "get manifest without token:"
curl -v -A "$UA" -H 'Accept: application/vnd.docker.distribution.manifest.v2+json' "$REGISTRY/v2/$IMAGE/manifests/$TAG" 2>&1 | grep -i 'www-authenticate'

echo "get token:"
TOKEN=$(curl -v -A "$UA" -s "$AUTH_SERVER?service=$AUTH_SERVICE&scope=repository:$IMAGE:pull" | jq -r '.token')
if [ -z "$TOKEN" -o "$TOKEN" = "null" ]; then
	echo "Failed to get token"
	exit 1
fi

echo "get manifest by tag:"
curl -v -A "$UA" -H 'Accept: application/vnd.docker.distribution.manifest.v2+json' -H "Authorization: Bearer $TOKEN" "$REGISTRY/v2/$IMAGE/manifests/$TAG"

echo "get manifest by digest:"
curl -v -A "$UA" -H 'Accept: application/vnd.docker.distribution.manifest.v2+json' -H "Authorization: Bearer $TOKEN" "$REGISTRY/v2/$IMAGE/manifests/$MANIFEST"

echo "get blob by digest:"
curl -v -o /dev/null -H 'Range: bytes=1024-10240' -A "$UA" -H "Authorization: Bearer $TOKEN" -L "$REGISTRY/v2/$IMAGE/blobs/sha256:$BLOB"
```