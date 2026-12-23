# spigot-javadoc

Static historical Javadoc served at [spigot-javadoc.s7a.dev](https://spigot-javadoc.s7a.dev/). Each Minecraft version lives under `docs/{source}/{version}/`. Proxy documentation uses the Velocity API version or the BungeeCord API version and release build.

## Pinned documentation

- Paper 26.2 and 26.3 use the official `paper-api` Javadoc artifacts for builds 129 and 273. The versioned public pages moved to later builds.
- Spigot 26.3 uses `spigot-api-26.3-R0.1-20261123.204233-11-javadoc.jar`. Purpur 26.3 uses `purpur-api-26.3.build.2662-stable-javadoc.jar`.
- For Purpur 1.14.1 through 1.16.4, the event classes come from the API patches at the last commit of each recorded Purpur build. The event Javadoc was generated with JDK 17 against the corresponding Paper API, JetBrains annotations, Guava and Commons Lang. These directories cover the indexed events only.
- Velocity 3.6.0-SNAPSHOT uses `velocity-api-3.6.0-20260711.012244-3-javadoc.jar` from PaperMC.
- BungeeCord 26.1 build 2119 uses the API Javadoc generated from [the release tag](https://github.com/SpigotMC/BungeeCord/tree/build/b2119) with `mvn -pl api -am -Pdist -Dbuild.number=2119 -DskipTests package`. Extract the API module's Javadoc JAR under `docs/bungee/26.1-2119/`. Use a separate directory for each published build.

## Updating mirrors

The [spigot-event-list downloader](https://github.com/sya-ri/spigot-event-list/tree/master/packages/downloader) resolves official Maven Javadoc archives and extracts the complete HTML, search indexes, styles, scripts, and license files. For example, to generate one historical version from a spigot-event-list checkout with this repository at its `spigot-javadoc` path:

```sh
pnpm --filter @spigot-event-list/downloader run start --version 26.2
```

In this repository, prepare the selected generated directories before staging:

```sh
python scripts/prepare-mirror.py spigot/26.2 purpur/26.2
git diff --cached --check
```

This removes trailing whitespace from generated text without changing documentation or license wording, and excludes Maven's `META-INF/MANIFEST.MF` packaging metadata from the static site. HTML pages, indexes, scripts, styles and license files remain present.

Publish only the version directories needed for historical reference links. Prefer versioned official Javadoc when available. The public [Spigot](https://hub.spigotmc.org/javadocs/spigot/) and [Purpur](https://purpurmc.org/javadoc/) Javadoc follows their latest API; use mirrors when those pages no longer document the required version.

Review the generated directories and verify the corresponding event links before opening a PR against `master`. GitHub Pages publishes `/docs` after merge. Keep the existing version directories, `docs/CNAME`, and `docs/.nojekyll` in place.
