The options for the MBED client can be found at the top of the `main.cpp`
file in the `mbed` folder.

```cpp
#define MY_PATH "/api/entry" // The path where the HTTP POST request will be sent to.
#define MY_SERVER "10.130.54.33" // This is the server where it will send the data
#define MY_AUTH_HEADER "bearer 0123456789" // The value of the Authorization header
#define WAIT_TIME 5000 // This is the time between data sends
#define USE_HTTPS 0 // Enable / Disable HTTPS (Currently not working)
```