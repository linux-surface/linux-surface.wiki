At the moment, this page is only relevant for the Surface Book 2.


## Surface Control Utility

The [`surface`][surface-control] command line utility (`surface-control` package) aims to provide a unified command line interface to various aspects of Microsoft Surface devices.
At the moment, this is utility is only relevant to the Surface Book 2.
It allows you to contol the power state of the discrete GPU (dGPU), change the performance mode (e.g. switch between _Default_, _Battery Saver_, _Better Performance_, and _Best Performance_) impacting the cooling behavior of the device, and control the clipboard latch (e.g. trigger undocking) directly from the command line.
Note that all these aspects can be manually triggered, e.g. via sysfs (see [[1][surface-acpi-perfmode],[2][surface-dgpu]]), and this utility only aims to provide a central, easy to use interface for it.

For more information, prlease refer to the help functionality of this utility, e.g. by running `surface --help` or `surface <command> --help`.


[surface-control]: https://github.com/qzed/linux-surface-control
[surface-acpi-perfmode]: https://github.com/qzed/linux-surfacegen5-acpi#setting-the-performance-mode
[surface-dgpu]: https://github.com/qzed/linux-surfacebook2-mshw0153
