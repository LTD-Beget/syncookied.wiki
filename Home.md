Welcome to the syncookied wiki!


# Frequently asked questions

### I get TCP resets! What to do?

Here's a checklist for you:

On protected server:
* make sure `tcpsecrets` module is loaded: 
    
    >\# lsmod|grep tcpse                                                                                                
    > tcpsecrets             16384  0 
    
* in `sysctl`:
   * net.ipv4.tcp_timestamps = 1
   * net.ipv4.tcp_window_scaling = 1
   * net.ipv4.tcp_syncookies = 2
* make sure `syncookied server` is running and accessible from firewall machine (for example: `echo YO | nc -u 192.168.20.253 1488` should report the contents of /proc/tcp_secrets file)
* make sure you're not using any NAT rules in iptables for protected IPs