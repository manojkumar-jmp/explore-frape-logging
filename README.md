# Logging in Frappe Framework
Frappe Framework provides a built-in error logging system that captures exceptions, records them in the database (Desk Logs) / file (Server Logs), and optionally notifies developers or system managers. This ensures that errors can be tracked, diagnosed, and resolved efficiently.

Frappe uses:
 * Python logging module
 * Its own logger names (frappe, bench, web and werkzeug (in dev mode)
   * If you don’t specify a logger name, Frappe may create a logger that does not have a file handler. Thus, no file output.
     ```
     frappe.logger("frappe").warning("This is an warning message in frappe.log")
     frappe.logger().warning("This message will not log in frappe.log")    
 * Its own handlers (file handlers / stderr handlers)
 * Per-app logger configuration
   * allow_site=True ensures log goes to site logs directory
     ```
     logger = frappe.logger("frappe", allow_site=True)
     logger.warning("This will be written to frappe.log")
     ```
Frappe's internal logger has two levels:
  * Logger level — controlled by "log_level"
    * common_site_config.json / site_config.json
     * This config does enable debug level, but ONLY for: ("frappe" logger, "web" logger, "bench" logger, werkzeug" logger)
     * Not for: (The default logger frappe.logger(), Custom logger names)
  * Handler level — controls what gets written to the file. (default WARNING)
    * Add a custom logger configuration

common_site_config.json / site_config.json
 * This config does enable debug level, but ONLY for: ("frappe" logger, "web" logger, "bench" logger, werkzeug" logger)
 * Not for: (The default logger frappe.logger(), Custom logger names)

## ARCHITECTURE

                      ┌────────────────────────────────┐
                      │        BROWSER / CLIENT        │
                      └────────────────────────────────┘
                                   │
                     JS Errors (Console Errors)
                                   │
                                   ▼
                      ┌────────────────────────┐
                      │  Browser Error Log     │
                      └────────────────────────┘


                    HTTP / API / Page Requests
                                   │
                                   ▼
         ┌─────────────────────────────────────────────────┐
         │                    WEB SERVER                   │
         │   (Python Controller, Desk, REST API, Hooks)    │
         └─────────────────────────────────────────────────┘
                            
                   Server Exceptions         User Actions
                            │                     │
                            ▼                     ▼
                      ┌────────────────────┐   ┌──────────────────┐
                      │     Error Log      │   │   Activity Log   │
                      └────────────────────┘   └──────────────────┘

             Background/Scheduled Jobs                Email Events
                         │                                │
                         ▼                                ▼
              ┌──────────────────────┐        ┌────────────────────────┐
              │ Scheduled Job Log    │        │  Email Queue + Log     │
              └──────────────────────┘        └────────────────────────┘


                              Worker (RQ) Queue Jobs
                                       │
                                       ▼
                          ┌─────────────────────────┐
                          │ Background Job (RQ) Log │
                          └─────────────────────────┘


                                      OTHER
                                       │
                                       ▼
                     ┌────────────────────────────────┐
                     │   Custom Logs (Your DocType)   │
                     └────────────────────────────────┘


                         SERVER-SIDE RAW LOG FILES
   frappe.log │ web.log │ worker.log │ worker.error.log │ scheduler.log

### Changing the log level for both Logger and Handler levels in production without restarting
Below method works to change log levels at runtime, it will not persist after a server restart.
#### Step 1: Dynamically Modify Logger Level
  ```
  import frappe
  import logging
  
  # Get the 'frappe' logger
  logger = frappe.logger("frappe")
  
  # Change the logger level to DEBUG
  logger.setLevel(logging.DEBUG)
  ```

#### Step 2: Dynamically Modify Handler Level
  ```
  import logging
  import frappe
  
  # Get the 'frappe' logger
  logger = frappe.logger("frappe")
  
  # Access the first handler (could be more than one)
  for handler in logger.handlers:
      handler.setLevel(logging.DEBUG)  # Set to DEBUG level for the handler
```
  

