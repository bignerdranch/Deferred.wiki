Deferred has high-level cross-platform support using Swift Package Manager.

[Docker for Mac](https://docs.docker.com/docker-for-mac/) and the [official Swift images for docker](https://hub.docker.com/_/swift/) image make it simple to build Deferred for Linux from a macOS host.

The most streamlined approach is to develop in the host like you normally would and execute the tests in a transient VM:

```sh
cd Developer/Deferred
docker run --rm -v ${PWD}:/swift -w /swift "swift:4.0.3" swift test
docker run --rm -v ${PWD}:/swift -w /swift "swift:4.1" swift test
docker run --rm -v ${PWD}:/swift -w /swift "swift:latest" swift test
```