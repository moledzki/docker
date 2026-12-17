docker
======

Various docker images

This repository is licensed under the MIT License; see [LICENSE](LICENSE).
Images built from this repository include the OCI
`org.opencontainers.image.licenses` label with the value `MIT`. Inspect it with:

```sh
docker image inspect --format '{{ index .Config.Labels "org.opencontainers.image.licenses" }}' IMAGE
```
