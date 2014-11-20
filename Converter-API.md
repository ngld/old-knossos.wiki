# Server API

All API endpoints are relative to the server's root. The official server is running at http://s1.nebula.tproxy.de .

* /api/converter/request

Request parameters:

| Parameter | Value |
| --------- |:----- |
| passwd | Your API key |
| data | The JSON data (repo configuration) which should be processed. |
| webhook (**optional**) | Once the conversion is complete, a POST request will be sent to this URL. The request will include the parameter "ticket" which will contain the ticket ID. |
  
JSON response:

| Name      | Type | Value |
| --------- | ---- |:----- |
| ticket | integer | The conversion ticket's ID. |
| token | string | A token which will be required to retrieve the result. |

* /api/converter/get_status/<ticket ID>
  
This endpoint returns an integer, here are all possible values and their meanings:

| Number | Explanation |
| -----: | :---------- |
| 1 | The request is waiting to be processed. |
| 2 | The converter is processing your request. |
| 3 | The conversion has been finished successfully. |
| 4 | An error occurred and the conversion could not be completed. |

* /api/converter/retrieve
  
Request parameters:

| Parameter | Value |
| --------- |:----- |
| ticket | The ticket's ID. |
| token | The ticket's token. |
  
JSON response:

| Name      | Type | Value |
| --------- | ---- |:----- |
| json | string | The generated JSON data |
| success | bool | Indicates whether the conversion was successful. |
| finished | bool | True if the converter is done with this request. |
| found | bool | False if the ticket ID wasn't found. |



# The JS Client

The official JS client can be found at http://s1.nebula.tproxy.de/static/converter.js .
It contains a class called "TaskWatcher".
* new TaskWatcher(url, ticket, interactive)
  
  The constructor takes a URL to the server (ws://s1.nebula.tproxy.de in this case) as the first parameter, a ticket ID as its second parameter and a boolean indicating whether the user will interact (answer CAPTCHAS).
  
  The class has the following other methods:

* on(event, callback)
  
  Event is one of the following: "log_message", "progress", "done"
  
  The callback will be called whenever the given event has been emitted by the server. The passed parameters depend on the event type.

| Event type | Parameters |
| ---------- | ---------- |
| log_message | msg: Contains a log message |
| progress | percent: Contains the current progress in percent (0 - 1), text: Describes the current progress (i.e. what every worker is doing right now), should be displayed using a monospaced font |
| done | success: This tells you whether the conversion suceeded or not. |

* emit(event, args)
  
  Allows the user to emit an event. **event** should be a string. **args** should be an array containing the parameters which will be passed to every event handler.
  NOTE: This throws an exception if the connection is not interactive (see constructor).

* connect()
  
  This method initiates the server connection and should be called after all event handlers have been set up.

* bootstrap_ui(tpl)
  
  This method sets up all necessary event handlers to display the default UI (a progress bar, a text box displaying each worker's progress and a logging window).

  The template parameter is optional. The default template is this:
  ```HTML
<h4><span class="glyphicon glyphicon-cog"></span> Progress</h4>
<hr>
<div class="progress">
    <div id="cv-pg-bar" class="progress-bar progress-bar-striped active" style="width: 0%;"></div>
</div>
<pre id="cv-pg-display">Initialising...</pre>
<br>
<h4><span class="glyphicon glyphicon-list"></span> Log</h4>
<hr>
<pre id="cv-log"></pre>
  ```
  The template must contain the following elements:
  * `#cv-pg-bar`: The progress bar, its width will be changed to reflect the current progress.
    Once the conversion is finished, the CSS classes `progress-bar-striped` and `active` will be removed and `progress-bar-success` (on success) or `progress-bar-danger` (on failure) will be added.
  * `#cv-pg-display`: This element displays the worker's progress. It should be a \<pre\> element.
  * `#cv-log`: This element displays the converter's log. It should be a \<pre\> element.