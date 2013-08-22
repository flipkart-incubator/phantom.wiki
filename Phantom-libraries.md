Phantom has a few libraries that are packaged such that they may be used fairly independently of the Phantom runtime - say within an application as a simple library. This is similar to some well known Spring projects like spring-jdbc.

See below for the list of libraries that Phantom currently has:

<table>

<tr><td colspan="2"><b>Unix Domain Socket transport for Netty</b></td></tr>

<tr>
<td nowrap>[[Unix Domain Socket transport for Netty]]</td>
<td>
A UDS transport for Netty. Useful for high volume calls to Netty on localhost i.e. avoids the TCP stack and issues of frequent open/close of sockets. Built around the <a href="https://code.google.com/p/junixsocket/">junixsocket</a> library
</td>
</tr>
<tr><td colspan="2"></td></tr>

</table>
