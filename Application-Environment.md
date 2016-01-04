use `import env` to import the environment 

# Logging
importing env automatically sets up the logger and appends folder paths to the base address.  It uses the Python Logging module.  use `env.log.<level>(message)` to print to the logger.  Where <level> = info, debug, warning, etc. and (message) is the message you want to log

The logger also appends to a log file called LOGFILE which should be located in the src directory