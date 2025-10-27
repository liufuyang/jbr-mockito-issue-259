# For JBR Issue 259

http://github.com/JetBrains/JetBrainsRuntime/issues/259

## How to repeat:

1. Prepare JBRSDK
<br>Download the newest Java 21 JBRSDK from
https://github.com/JetBrains/JetBrainsRuntime/releases/tag/jbr-release-21.0.8b1163.62
<br>Extract JBRSDK to a path, such as `c:/java/c:/java/jbrsdk-21.0.8-windows-x64-b1163.62/`
2. Clone this repo <br>
Setup the JBRSDK path in [build.gradle.kts](app/build.gradle.kts) to the 
correct JBRSDK installation location
3. Run the only Unit test `AppTest.testMockitoAgent` or via command
` ./gradlew test --tests "jbr.mockito.issue.AppTest.testMockitoAgent"`

## Error log:
```
./gradlew test --tests "jbr.mockito.issue.AppTest.testMockitoAgent"

> Task :app:test FAILED
#
# A fatal error has been detected by the Java Runtime Environment:
#
#  Internal Error (reflection.cpp:667), pid=21780, tid=37672
#  guarantee(resolved_class->is_subclass_of(member_class)) failed: must be!
#
# JRE version: OpenJDK Runtime Environment JBR-21.0.8+9-1163.62-nomod (21.0.8+9) (build 21.0.8+9-b1163.62)
# Java VM: OpenJDK 64-Bit Server VM JBR-21.0.8+9-1163.62-nomod (21.0.8+9-b1163.62, mixed mode, sharing, tiered, compressed oops, compressed class ptrs, g1 gc, windows-amd64)
# No core dump will be written. Minidumps are not enabled by default on client versions of Windows
#
JNI global refs:
JNI global refs: 16, weak refs: 0

JNI global refs memory usage: 835, weak refs: 833

OOME stack traces (most recent first):
Classloader memory used:
Loader bootstrap                                                                       : 816K
Loader jdk.internal.loader.ClassLoaders$AppClassLoader                                 : 82616B

Classes loaded by more than one classloader:
Class java.lang.ThreadBuilders$BoundVirtualThread                                     : loaded 2 times (x 109B)
Class java.net.URLStreamHandler                                                       : loaded 2 times (x 83B)
Class jdk.internal.reflect.DelegatingClassLoader                                      : loaded 2 times (x 101B)
Class sun.net.www.protocol.file.Handler                                               : loaded 2 times (x 84B)
Class java.lang.ClassLoader                                                           : loaded 2 times (x 101B)
Class java.lang.ref.Finalizer$FinalizerThread                                         : loaded 2 times (x 105B)
Class java.lang.ref.Reference$ReferenceHandler                                        : loaded 2 times (x 105B)
Class java.lang.Thread                                                                : loaded 2 times (x 105B)
Class jdk.internal.loader.ClassLoaders$BootClassLoader                                : loaded 2 times (x 110B)
Class java.security.SecureClassLoader                                                 : loaded 2 times (x 102B)
Class java.net.URLClassLoader                                                         : loaded 2 times (x 112B)
Class java.lang.VirtualThread                                                         : loaded 2 times (x 109B)
Class jdk.internal.loader.ClassLoaders$AppClassLoader                                 : loaded 2 times (x 111B)
Class java.io.FileOutputStream                                                        : loaded 2 times (x 87B)
Class sun.net.www.protocol.jar.Handler                                                : loaded 2 times (x 84B)
Class jdk.internal.loader.BuiltinClassLoader                                          : loaded 2 times (x 110B)
Class java.io.File                                                                    : loaded 2 times (x 121B)
Class jdk.internal.misc.InnocuousThread                                               : loaded 2 times (x 105B)
Class jdk.internal.loader.ClassLoaders$PlatformClassLoader                            : loaded 2 times (x 110B)
Class java.lang.BaseVirtualThread                                                     : loaded 2 times (x 108B)

# An error report file with more information is saved as:
# C:\sbs\workspace\jbr-mockito-issue\app\hs_err_pid21780.log
[0.322s][warning][os] Loading hsdis library failed
#
# If you would like to submit a bug report, please visit:
#   https://youtrack.jetbrains.com/issues/JBR
#

FAILURE: Build failed with an exception.
```

