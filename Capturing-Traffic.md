### How to Capture Traffic from the B&O Mobile Phone App

As the author of homebridge-beoplay I do not have access to all of the combinations of Bang & Olufsen hardware and multiroom experiences that are out there, and as such I may need users of the plugin to contribute samples of the network traffic that is sent from the B&O app on your iOS or Android device in order to fix bugs or add features to the plugin.

This is fairly simple to do as the network traffic that is sent from your phone to the device is not encrypted, and uses the standard web HTTP protocol. The easiest way to achieve this is to capture this traffic with a local HTTP proxy running on a laptop or desktop computer, and configure your phone to send the application web traffic via this proxy in order to capture it. 

There are a number of web proxies that you can use, however I would recommend using Charles Proxy for most users new to this. The following are some guides on how to setup the proxy and configure your phone correctly. You can feel free to ignore any parts of these guides that refer to installing certificates or proxying SSL/TLS traffic as the B&O app does not encrypt data on your local home network.

* iOS: [Capture HTTP and HTTPS network traffic from iPhone using Charles](https://medium.com/@alibugra/capture-http-and-https-network-traffic-from-iphone-using-charles-38d50ebec0ec)
* Android: [How to capture Android network traffic with Charles Proxy?](https://manyandroid.app/capture-android-network-traffic-charles-proxy/)