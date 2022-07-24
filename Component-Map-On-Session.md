#### Description
The content below shows the steps to integrate interaction with IoT modules into the application


Every time a user starts a session, the underlying system does some steps before the session actually starts.

* **Step 1:** The application will publish all setting values to modules
* **Step 2:** The application sends a session command to all modules and those modules will start itself
* **Step 3:** The application sends a request for status to all module that verifies and ensure all of them are started
* **Step 4:** The application will subscribe on all related topics ***/status**, if all statuses are 1 (OPENED) then go to the next step. After this step, the session is actually started
* **Step 5:** This step is in session, the application will publish the session time left to all modules every 1 second
* **Step 6:** The session time out, send a session command to all modules to stop them

#### Diagram
* PDF Version: https://drive.google.com/file/d/1L1KFpTRdFPVpeAXb197Qtk6d94xtPjkY/view?usp=sharing

![Component Map On Session drawio](https://user-images.githubusercontent.com/22916718/180657406-de3ca50a-1e95-45ea-ba5e-de95b4e90d71.png)


