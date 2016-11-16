Deferred has high-level, cross-platform support building using Swift Package Manager and deploying Linux.

[Docker for Mac](https://docs.docker.com/docker-for-mac/) and the [swiftdocker/docker-swift](https://github.com/swiftdocker/docker-swift) image provide great support for building Deferred for Linux from a macOS host.

While a Linux image allows development from within the VM, a streamlined approach is to develop like you would normally and run one-time images for executing the tests:

```sh
cd Projects/Deferred
docker run --rm -v ${PWD}:/swift -w /swift "swiftdocker/swift:latest" swift test
```