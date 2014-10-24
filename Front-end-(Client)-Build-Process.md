### Overview

This page describes how the frontend build process works, i.e. how JS and CSS as well as static assets like images are built and served to the browser.

### Client side source files

Frontend bundles are all configured in `lib/client`, and are arranged per "page" and per-feature. i.e. "about-us" is a page, while "feature-bootstrap" is a feature.

### Configuration

Like most behaviour in the project, the build process is configured using the convict.js library and environment variables. The build process configuration variables are found as part of the project variables in `config/index.js`. Here are the relevant ones:
```
  minify_builds: {
    doc: "Minification/uglification enablement",
    format: ["true", "false"],
    default: "true",
    env: "KLSG_MINIFY_BUILDS"
  },
  per_request_build: {
    doc: "Per request components build enablement",
    format: ["true", "false"],
    default: "false",
    env: "KLSG_PER_REQUEST_BUILD"
  }
```

The defaults, which the Staging and Production servers use is to minify builds (`minify_builds`) and then not build them on every request.

For the development environment, these defaults are overwritten with environment variables, contained in the file `config/environments/env.vagrant.sh`:
```
export KLSG_PER_REQUEST_BUILD=true
export KLSG_MINIFY_BUILDS=false
```
i.e. for development, it defaults to building on every request instead of on boot, and it does not minify the builds.

### Building

### Client side destination files

Currently they are built to `/public` with their respective view name e.g. `/public/condos.js`.