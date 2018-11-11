# Gateway

* The gateway shall be easily accessible by the user via the APP or the web interface
* It shall be easy to add/remove sensors by dragging and dropping.
* For each user there shall be a workspace that shall contain a library with all the available sensors and a map with the sensors locations
* When dragging and dropping on the map the gateway will automatically search for the specified sensor and if found it will register it only with the basic services.
* The user shall be able to select any feature and activate it on every supported sensor module, when applicable.
* The user shall also be allowed to create it's own services and program them on the sensor. To check the MIT App inventor programming style
* The user shall be able to open close or configure all same type sensors/actuators at a time.
* The gateway software shall be separated as it follows:
   * boot-loader - basic services, SW update and debug possibilities
   * application - how to interact with the sensors, debug and data exchange with the user
   * calibration part - change limit values easily using the app.
   * security software - encrypting, answer-question mechanism, correction codes…
* The gateway application part shall be easily reprogrammed by the user or in case any updates are issued by the producer. i.e 