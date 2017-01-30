# linking
```
# cloning into AOSP
cd ~/Documents/Android/android-7.1.1_r10/external
git clone git@github.com:lucasduffey/wpa_supplicant.git wpa_supplicant_8
```

# compiling examples
* How can I efficiently do this? to ensure a commit builds properly?
* What CTS tests do I need to run to ensure it works properly? 
```
# prepare environment
cd $AOSP_ROOT
source build/envsetup.sh
lunch aosp_angler-userdebug

# make - you DO need JAVA_HOME and PATH
JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 PATH=/usr/lib/jvm/java-8-openjdk-amd64/bin:$PATH mm wpa_supplicant -j32

# result
file out/target/product/bullhead/system/bin/wpa_supplicant
```

# compilation results
example unstripped binary location: ```./out/target/product/bullhead/obj/EXECUTABLES/wpa_supplicant_intermediates/LINKED/wpa_supplicant```

# cleaning
```
make clobber
```

# Contributing

https://github.com/lucasduffey/android/wiki/contributing-to-AOSP

* wpa_supplicant (http://w1.fi/cgit/hostap/tree/CONTRIBUTIONS)
 * email hostap@lists.infradead.org
 * generating patches - TODO
 * emailing patches - TODO