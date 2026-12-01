# Rolling-release test ISO

Builds Sunshine OS from the **newest commit of the development branch** (`Development_Anesthesia` of SunshineOS and sunshineos-repo),
fetched on every run, inside Docker. The stable testing channel (`main`) is `docker/docker-compose.yml` in the SunshineOS repository;
both use the same builder, documented in `docker/README.md` there.

```
cd iso-rolling
docker compose run --rm --build iso            # -> output/*.iso, SHA256SUMS, build-info.json (the commits that were built)
docker compose run --rm --build boot-test      # -> output/boot-test/report.json and screenshots; exit code 0 = passed
```

A rolling build is a test build (`FAST=1` by default; `FAST= docker compose run --rm --build iso` for release compression). To test
another branch or commit: `SUNSHINE_REF=<ref> TOOLS_REF=<ref> docker compose run --rm --build iso`.
