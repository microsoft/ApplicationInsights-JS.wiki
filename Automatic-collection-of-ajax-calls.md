**Ajax calls** are instrumented by overriding prototype.open and prototype.send functions, and onreadystatechange event handler of XMLHttpRequest. 

Below is the ajax monitoring sequence chart:

* **XHR** – an instance of XMLHttpRequest
* **User-defined** callbacks – while appInsights subscribes (‘attaches’) to XMLHttpRequest.onreadystatechange event there might be other event handlers before or after (if user subscribed before or after initialization of appInsights object).
* **AjaxMonitor** and **AjaxRecord** are the new appInsights entities added for supporting ajax monitoring.
* **AppInsights** is the object exposing our public API (trackXXX methods) and initializing javascript monitoring.

![](https://cloud.githubusercontent.com/assets/10049593/11410408/fe9c0b0e-937b-11e5-9047-19435bfdfa8a.png)