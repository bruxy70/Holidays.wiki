# Before submitting an issue, please check these frequent questions and known limitations

   * Many of the submitted `bugs` are not really errors in the integration, but rather questions about the configuration of the Lovelace card, or issues with a custom card. Please note, that what this integration does is, it update the state and attributes of the `calendar` entity. It does not do anything with the way it is presented on the screen. I am happy to help (if I can), but please open these issues as **question**, not **bug**. Thanks for your help!

   * You can create multiple entities by just adding new Garbage Connection integration entries. It will group **all devices** under a single Garbage Collection panel. You can add as many entries as you want, there is no limitation.

   * If you want to **delete the integration**, please first remove the configured sensors (if you have configured them from in Configuration/Integration)

   * You have to **restart HA** after installing are removing the integration.

   * More to come...

# Please respect the following rules:
1. Before creating a new issue, search the issues if a similar issue did not exist.
2. If you are a developer, consider creating a pull request with your suggested change.
3. Please use the device `DOWNLOAD DIAGNOSTICS` to include the configuration detail with the ticket. Without this, I will not be able to troubleshoot it. For bugs, please enable debug log level detail for the integration and include the log. It will help a lot to know what is going on. Thanks.