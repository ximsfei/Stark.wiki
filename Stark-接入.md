## Stark 接入

1. 在最外层build.gradle中添加依赖：

```gradle
buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        classpath 'com.ximsfei:stark-gradle:0.0.3'
    }
}
```

2. 在Android application项目的build.gradle中应用插件，添加运行时库依赖:

```gradle
apply plugin: 'com.android.application'
apply plugin: 'com.ximsfei.stark'

dependencies {
    implementation 'com.ximsfei:stark-core:0.0.3'
    implementation 'io.sigpipe:jbsdiff:1.0'
}
```

*注：stark-core 依赖 jbsdiff 进行资源文件的合并操作，所以项目中需要添加对 jbsdiff 的依赖*

3. 在`Application`的`attachBaseContext`中初始化:

```java
public class YourApp extends Application {
    @Override
    protected void attachBaseContext(Context base) {
        super.attachBaseContext(base);
        Stark.get().load(base);
    }
}
```
*注：推荐使用一个空的代理Application来初始化，Application中的业务代码放到自定义的类中去实现，这样就可以修复Application的构造方法了。*

4. 从服务端获取补丁包后，调用`applyPatchAsync`方法使补丁生效:

```java
public class AnyClass {
    public void applyPatch(Context context, String path) {
        Stark.get().applyPatchAsync(context, path);
    }
}
```

## Stark 制作补丁

1. 执行Android Gradle Task `assemble+BuildType`，打包生成apk。

2. 执行完1中任务后，执行Stark Gradke Task `starkBackup+BuildType`，备份生成补丁所需要的文件。

你也可以选择在[stark.properties](#stark-配置文件)中启用自动备份的开关，这样就不需要手动执行backup任务了。

3. 修复代码或资源，执行Stark Gradle Task `starkGeneratePatch+BuildType`，重打包apk，根据备份的文件生成补丁包。

## Stark ProGuard

```pro
-keep class com.ximsfei.stark.core.runtime.** {public *;}
```

## Stark 配置文件

> stark.properties

```properties
# 开启自动备份，在执行完assemble命令后，Stark会自动执行备份任务。
autoBackup=false

# 开启allStark开关，在执行完assemble命令时，Stark会自动在所有BuildType(debug/release)中注入热修复相关的代码。
allStark=false

# 关闭allStark开关，开启releaseStark，在执行完assemble命令时，Stark会自动在release版本中注入热修复相关的代码。
releaseStark=true

# 如果你的项目中使用了multi dex，你最好在build.gradle中移除`multiDexEnabled=true`，并且在这里打开multi dex开关。
multiDexEnabled=false
```

> stark-rules.pro

```text
# -include 指定包名下的类，在将来可能需要被修复。
-include: applicationId.
# -include 指定包名下的类，在将来不需要被修复，例如：android support库，稳定的第三方库等等。
-exclude: android.support.
```