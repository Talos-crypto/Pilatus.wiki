> Taken from "CryptoSense: Extending and Optimizing the Talos Framework" by Lukas Burkhalter and Alexander Viand

Normally, Android applications are developed with AndroidStudio provided by Google, therefore, we provide a short Tutorial on how to integrate and interact with our client library. Our Android client library is shipped as an Android module, which can be easily included in projects. The IDE uses Gradle for building projects. To include the module, navigate to 'settings.gradle' file of your project and add the following lines.

    include ':app', ':talosmodule'
    project (':talosmodule'). projectDir =new File ( rootProject . projectDir , '/ TalosModuleApp / talosmodule ')
    