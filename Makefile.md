# Commands

## `install-deps`

Installs all Go dependencies. All other dependencies as outlined in the build instructions need to be installed separately. The steps may vary between distributions and operating systems.

## `components`

Builds all JavaScript frontend components so that they can be embedded into the application during the build process. The build will fail if the components are not built.

## `build`

Builds the application including all integrated components. Dependencies need to be installed. If the environment variable USE_UPX is set to true, upx is used to compress the binary.

## `clean`

Removes all files that are created by this Makefile.

## `rebuild`

Runs `clean` and builds the application afterwards. If the environment variable USE_UPX is set to true, upx is used to compress the binary.

## `run`

Builds all integrated components and runs the application.

## `test`

Runs all tests in the application.

## `test/coverage`

Runs all tests in the application and exports a coverage report.

## `install`

Builds and installs the application on the current system. Another destination can be specified through the DESTDIR environment variable. If the environment variable USE_UPX is set to true, upx is used to compress the binary.

## `package/deb`

Packages the application. This command will only work on Debian systems with `dpkg-deb` installed. If the environment variable USE_UPX is set to true, upx is used to compress the binary.