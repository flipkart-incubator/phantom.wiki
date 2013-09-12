The Command protocol was evolved at Flipkart and is used by PHP processes to communicate with the fk-w3-agent. The fk-w3-agent is a Phantom predecessor proxy daemon.
The Command protocol is defined as follows:

```xml
A Command has this structure:
+------------+---------+------------+--------------+---+---------------+------------+--------------+---+---------------+----+
| delim char | command | delim char | param name 1 | = | param value 1 | delim char | param name n | = | param value n | \n |
+------------+---------+------------+--------------+---+---------------+------------+--------------+---+---------------+----+
+------------+
| data bytes |
+------------+ 
where
 - Command and params appear on a single line terminating in '\n' char
 - 'delim char' is any non-ascii character
 - 'command' is an arbitrary sequence of characters
 - 'param name'='param value' can repeat any number of times. Are of type : arbitrary sequence of characters
 - 'data' is an arbitrary sequence of bytes
 
Response from Command execution has this structure:
 
+--------+----+
| status | \n |
+--------+----+
(or)
+--------+-------------+-------------+----+
| status | white space | data length | \n |
+--------+-------------+-------------+----+
+------------+
| data bytes |
+------------+
```