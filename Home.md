
# android通过插件方式换肤。

 插件中存储图片，文字颜色，动画等。

核心是获取插件中的资源Resources，通过PluginResource使用插件的资源。
获取插件资源的代码如下：
public static Resources getPluginResource(String apkPath,Resources resources){
        try {
            if(TextUtils.isEmpty(apkPath)){
                return null;
            }
            AssetManager assetManager = AssetManager.class.newInstance();
            Method method = assetManager.getClass().getMethod("addAssetPath",String.class);
            method.invoke(assetManager,apkPath);
            Resources pluginResources = new PluginResources(assetManager,resources.getDisplayMetrics(),resources.getConfiguration());
            return pluginResources;
        } catch (InstantiationException e) {
            e.printStackTrace();
        } catch (IllegalAccessException e) {
            e.printStackTrace();
        } catch (NoSuchMethodException e) {
            e.printStackTrace();
        } catch (InvocationTargetException e) {
            e.printStackTrace();
        }

        return null;
    }