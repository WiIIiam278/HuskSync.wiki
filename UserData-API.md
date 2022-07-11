[![HuskSync banner](https://raw.githubusercontent.com/WiIIiam278/HuskSync/master/images/banner-graphic.png)](https://github.com/WiIIiam278/HuskSync)
# UserData API v2

HuskSync provides an API for fetching and retrieving `UserData`; a snapshot of a user's synchronization.

This page assumes you've read the [[API]] introduction and have imported the HuskSync API into your repository.

## Table of contents
1. Getting an instance of the API

## UserData API
### 1. Creating a class to interface with the API
- Unless your plugin completely relies on HuskSync, you shouldn't put HuskSync API calls into your main class, otherwise if HuskSync is not installed you'll encounter `ClassNotFoundException`s
```java
public class HuskSyncAPIHook {

    public HuskSyncAPIHook() {
        // Ready to do stuff with the API
    }

}
```
### 2. Checking if HuskSync is present and creating the hook
- Check to make sure the HuskSync plugin is present before instantiating the API hook class
```java
public class MyPlugin extends JavaPlugin {

    public HuskSyncAPIHook huskSyncAPIHook;

    @Override
    public void onEnable() {
        if (Bukkit.getPluginManager().getPlugin("HuskSync") != null) {
            this.huskSyncAPIHook = new HuskSyncAPIHook();
        }
    }
}
```

### 3. Getting an instance of the API
- You can now get 
```java
import net.william278.husksync.api.HuskSyncAPI;

public class HuskSyncAPIHook {

    private final HuskSyncAPI huskSyncAPI;

    public HuskSyncAPIHook() {
        this.huskSyncAPI = HuskSyncAPI.getInstance();
    }

}
```