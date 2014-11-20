Please report any issues to: <https://github.com/mcafee/mysql-audit/issues>

This includes: bugs, feature requests and questions regarding installation/configuration/functionality.

Please try to describe the issue verbosely. Try to see if it reproduces and include a detailed description on how to reproduce.

Make sure to include the full MySQL Server version and AUDIT Plugin version. To print MySQL Server version: log into MySQL and execute the command:

    status

Please include with the issue all AUDIT plugin settings used for configuration in `my.cnf` and the output of the AUDIT plugin in the MySQL error log. Error log file location can be queried by running the following command:

    show global variables like 'log_error'
