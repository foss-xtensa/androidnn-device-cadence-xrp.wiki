https://source.android.com/setup/build/building-kernels for getting android GKI kernel sources.

* find branch for the target kernel in the above page. Currently they're named common-androidxx-y.yy (e.g. common-android12-5.10)
* get the source:
```
mkdir kernel-rebuild
cd kernel-rebuild
repo init -u https://android.googlesource.com/kernel/manifest -b common-androidxx-y.yy
repo sync
```
* build the config with `BUILD_CONFIG=common/build.config.gki.x86_64 build/build.sh -j8`
* if needed, add BUILD_NUMBER=XXXX to add -abXXXX to the built kernel version string
* there's EXT_MODULES environment variable recognized by the build/build.sh, but it's easier to stop kernel build after it sets up all links and generated files, grab PATH and kernel make command line from the console and build XRP kernel module using this information. E.g.:
```
PATH=/home/jcmvbkbc/ws/tensilica/projects/201709-androidnn/androidnn-kernel-12/build/build-tools/path/linux-x86:/home/jcmvbkbc/ws/tensilica/projects/201709-androidnn/androidnn-kernel-12/prebuilts-master/clang/host/linux-x86/clang-r416183b/bin:/home/jcmvbkbc/ws/tensilica/projects/201709-androidnn/androidnn-kernel-12/prebuilts/gas/linux-x86:/home/jcmvbkbc/ws/tensilica/projects/201709-androidnn/androidnn-kernel-12/out/android12-5.10/common/host_tools

cd xrp/xrp-kernel
make LLVM=1 LLVM_IAS=1 DEPMOD=depmod DTC=dtc \
        KSRC=/home/jcmvbkbc/ws/tensilica/projects/201709-androidnn/androidnn-kernel-12/out/android12-5.10/common \
        CONFIG_XRP_HW_SIMPLE=m "$@"
```