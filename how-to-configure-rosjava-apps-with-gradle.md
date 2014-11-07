# Rosjava Apps

## Development Environment
Two ways to develop Android apps with rosjava.

1. ROS development with rosjava installation  
You can build the multiple packages in one shot; running catkin_make, at the catkin workspace. Under the hood, each android stack calls out to gradle. Refer to this [link](http://wiki.ros.org/android/Tutorials/hydro/Installation%20-%20Ros%20Development%20Environment).
2. **Android Studio development without rosjava installation :sparkles:  
The populated build script connects your project to github repository, requiring no rosjava core library. Refer to this [link](http://wiki.ros.org/android/Tutorials/hydro/Installation%20-%20Android%20Studio%20Development%20Environment).**

> **Note**: The following way supports only the official msgs such as std_msgs. To use unofficial msgs, need to add any artifacts (.jar) for rosmsgs into libs or need to [generate java files from packages in catkin workspace.](http://wiki.ros.org/rosjava/Tutorials/hydro/Unofficial%20Messages)


## Android Studio

### installaton
Download and install [Android Studio](https://developer.android.com/sdk/installing/studio.html).

### Prepare the Android SDK
Prepare any of the following APIs.  
> [Android SDK Versions](http://wiki.ros.org/sig/Rosjava/Android%20SDK%20Versions)  

> * API 10 (Gingerbread)  
* API 13 (Honeycomb)  
* API 17 (Jellybean)  

### Create a new project

## Edit the subproject's build.gradle
Utilize **remote** dependencies as a core library.

> **Note**: Probably the followings does not support the latest gradle.

> * **Gradle build tools: 0.12.+**  
Refer to the project's build.gradle  
* **Wrapper: 1.10**  
Refer to distributionUrl of gradle-wrapper.properties

Add repositories.

```groovy
repositories {
    maven {
        url 'https://github.com/rosjava/rosjava_mvn_repo/raw/master'
    }
    mavenCentral()
}
```

Add dependecies.  
Some "exclude group:" are a workaround for [this issue](https://github.com/rosjava/android_core/issues/209)

```groovy
dependencies {
    compile ('org.ros.android_core:android_honeycomb_mr2:[0.1,0.2)') {
        exclude group: 'junit'
        exclude group: 'xml-apis'
    }
    compile 'org.ros.rosjava_messages:std_msgs:[0.1,)'
    compile 'org.ros.rosjava_messages:sensor_msgs:[0.1,)'
}
```

Add packagingOptions

```groovy
packagingOptions {
      exclude 'META-INF/LICENSE.txt'
      exclude 'META-INF/NOTICE.txt'
}

```

## Edit AndroidManifest.xml
Add the permission below.

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

Add MasterChooser and NodeMainExecutor

```xml
<!-- To set up the connection to the master -->
<activity android:name="org.ros.android.MasterChooser" />

<!-- To manage to execute nodes like the node handler -->
<service android:name="org.ros.android.NodeMainExecutorService" >
    <intent-filter>
        <action android:name="org.ros.android.NodeMainExecutorService" />
    </intent-filter>
</service>
```

## Sync the project
Sync your project with gradle files.

## MainActivity class
```java
package ...;

import ...

// Do not extend Activity, but RosActivity
public class MainActivity extends RosActivity{

    public MainActivity() {
        super("Example", "Example");
    }

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
    }

    @Override
    protected void init(NodeMainExecutor nodeMainExecutor) {
    	// A unique part for ROS
    }
}

```

## Add a node class

```java
public class ExampleNode implements AbstractNodeMain {
	// To be seen by RosCore
	@Override
    public GraphName getDefaultNodeName() {
        return GraphName.of("ExampleNode");
    }

    @Override
    public void onStart(final ConnectedNode connectedNode) {
        // Define any publishers, subscribers, servers or clients..
    }

    @Override
    public void onShutdown(Node node) {
        //
    }

    @Override
    public void onShutdownComplete(Node node) {
        //
    }
}

```

## Generate a instanse of the node class

```java
public class MainActivity extends RosActivity{
	...

	@Override
	protected void init(NodeMainExecutor nodeMainExecutor) {
	    ExampleNode exampleNode = new ExampleNode(this);

	    NodeConfiguration nodeConfiguration = NodeConfiguration.newPublic(
	            InetAddressFactory.newNonLoopback().getHostAddress());
	    nodeConfiguration.setMasterUri(getMasterUri());

	    nodeMainExecutor.execute(exampleNode, nodeConfiguration);
	}
}
```

## References
[ROS wiki - ROS Development Environment](http://wiki.ros.org/android/Tutorials/hydro/Installation%20-%20Ros%20Development%20Environment)  
[ROS wiki - Android Studio Development Environment](http://wiki.ros.org/android/Tutorials/hydro/Installation%20-%20Android%20Studio%20Development%20Environment)  
[GitHub rosjava_core - Latest official documentation](http://rosjava.github.io/rosjava_core/latest/index.html)  
[GitHub rosjava_core - Overview summery](http://rosjava.github.io/rosjava_core/0.1.6/javadoc/overview-summary.html)
