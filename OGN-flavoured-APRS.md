[APRS](http://www.aprs.org) is a text-based protocol used by amateur radio operators for packet data which provides a simple way of subscribing to the information. It has been ported to the internet as [APRS-IS](http://www.aprs-is.net).

As of version 0.2.6, there are four kind of APRS messages:

[[SenderBeacon]] (aircraft) and [[ReceiverBeacon]] messages are both of APRS data type "position with timestamp" and therefore similar in structure. [[ReceiverStatus]] messages don't include the position, but loads of health information instead. Finally, [[Comment]] messages make sure the connection is kept alive.