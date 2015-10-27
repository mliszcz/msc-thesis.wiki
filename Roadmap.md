
This is a draft of project's roadmap. Does not include writing the tesis,
but the thesis will be prepared altogether with the core software components.

# Winter 2015

*Estimated capacity is ~ 8-16h weekly.*

0. *01.12 [1 month]* get familiar with available Taurus Qt widgets;
   prepare **complete** specifications for our widgets; start implementation

   widgets:
   * number input (spinner)
   * text input
   * checkbox
   * plot (timeseries)
   * device tree
   * ...

   links:
   * http://www.taurus-scada.org/en/stable/users/ui/forms.html

0. *01.01 [1 month]* finish widgets implementation (this includes
    required changes / updates in *tangojs* component and *connector*
    interface); local-connector shall be complete by that time

    **DEADLINE**: ship demo with all widgets and features

0. *01.02 [1 month]* implement backend-connectors:

    * RESTful for mTango
    * web-socket based for Taurus Web

# Spring 2016

0. *01.04 [2 months]* build the application using prepared
    widgets

0. TODO
