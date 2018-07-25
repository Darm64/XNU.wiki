# Building XNU for Arm64/Aarch64

## Getting SDK ready
**WARNING:** This will make Xcode useless for iOS Apps.

There are a few tools needed in order to successfully build XNU, and a lot of 
headers are missing. This guide will help you get most of them. 

### Defines
To make things easier, let's just define some useful variables

**SDKPATH**

`SDKPATH="$(xcrun --sdk macosx --show-sdk-path)"`

**TOOLCHAINPATH**

`TOOLCHAINPATH="$(xcode-select -p)/Toolchains/XcodeDefault.xctoolchain"`


### Installing necessary Tools & SDKs
Tools needed:
- **dtrace**

Missing headers
- **AvailabilityVersions**
- **libplatform**
- **libdispatch**

#### Getting sources

```
mkdir Dependencies && cd ./Dependencies
curl https://opensource.apple.com/tarballs/dtrace/dtrace-262.tar.gz | tar -xf-
curl https://opensource.apple.com/tarballs/AvailabilityVersions/AvailabilityVersions-32.tar.gz | tar -xf-
curl https://opensource.apple.com/tarballs/libplatform/libplatform-161.tar.gz | tar -xf-
curl https://opensource.apple.com/tarballs/libdispatch/libdispatch-913.1.6.tar.gz | tar -xf-
cd ..
git clone https://github.com/aBradleyUno/RaspberryPi-XNU.git xnu
```

### Installing tools

```
cd ./Dependencies/dtrace-262
mkdir -p obj dst sym
xcodebuild install -target ctfconvert -target ctfdump -target ctfmerge ARCHS="x86_64" SRCROOT="${PWD}" OBJROOT="${PWD}/obj" SYMROOT="${PWD}/sym" DSTROOT="${PWD}/dst"
sudo ditto "${PWD}/dst/${TOOLCHAINPATH}" "${TOOLCHAINPATH}"
cd ../..

```

### Installing missing Header Files

```
cd ./Dependencies/AvailabilityVersions-32
mkdir -p dst
make install SRCROOT="${PWD}" DSTROOT="${PWD}/dst"
sudo ditto "${PWD}/dst/usr/local" "${SDKPATH}/usr/local"
cd ../../xnu
mkdir -p BUILD.hdrs/obj BUILD.hdrs/sym BUILD.hdrs/dst
make installhdrs SDKROOT=macosx ARCH_CONFIGS=X86_64 SRCROOT="${PWD}" OBJROOT="${PWD}/BUILD.hdrs/obj" SYMROOT="${PWD}/BUILD.hdrs/sym" DSTROOT="${PWD}/BUILD.hdrs/dst"
touch libsyscall/os/thread_self_restrict.h
xcodebuild installhdrs -project libsyscall/Libsyscall.xcodeproj -sdk macosx ARCHS="x86_64 i386" SRCROOT="${PWD}/libsyscall" OBJROOT="${PWD}/BUILD.hdrs/obj" SYMROOT="${PWD}/BUILD.hdrs/sym" DSTROOT="${PWD}/BUILD.hdrs/dst"
sudo chown -R root:wheel BUILD.hdrs/dst/
sudo ditto BUILD.hdrs/dst "${SDKPATH}"
cd ../Dependencies/libplatform-161
sudo ditto "${PWD}/include" "${SDKPATH}/usr/local/include"
sudo ditto "${PWD}/private"  "${SDKPATH}/usr/local/include"
cd ../libdispatch-913.30.4
mkdir obj sym dst
xcodebuild install -sdk macosx -target libfirehose_kernel SRCROOT=$PWD OBJROOT=$PWD/obj SYMROOT=$PWD/sym DSTROOT=$PWD/dst ENABLE_BITCODE=no
sudo ditto $PWD/dst/usr/local "${SDKPATH}/usr/local"
cd ../../xnu
```

A workaround that will break something.
```
sudo mv $TOOLCHAINPATH/usr/lib/clang/9.0.0/lib/darwin/libclang_rt.cc_kext.a $TOOLCHAINPATH/usr/lib/clang/9.0.0/lib/darwin/libclang_rt.cc_kext.a.BK
sudo mv $TOOLCHAINPATH/usr/lib/clang/9.0.0/lib/darwin/libclang_rt.cc_kext_ios.a $TOOLCHAINPATH/usr/lib/clang/9.0.0/lib/darwin/libclang_rt.cc_kext.a 

```
## Compiling XNU for ARM 

`make -j$(sysctl -n hw.ncpu) SDKROOT=macosx ARCH_CONFIGS=ARM64 KERNEL_CONFIGS=release BUILD_WERROR=0`
