# XMG1915-18EP CLI write access unlock

The Zyxel XMG1915-18EP is a unique compelling switch for my home needs with 2xSFP+ (no vendor lock-in for the optics), 8x2.5GBASE-T(4xPoE++, 4xunpowered). With a Noctua NF-A4x20 FLX fan fod (pin-swap required according to colour coding) it is by far the quietest option of this caliber.

It has a CLI, yet it only allows reading by default and required the godawful web-interface or vendor cloud for even the most basic changes.

Hence, I provide a modded firmware based on the official `V4.80(ACGQ.4)C0` from October 07, 2026, almost 2 years after the last update. Just install as usual via web if, going back to stock is also unproblematic.

The firmware is not based on Linux but a rather unremarkable Cisco-style embedded NOS called ZyXEL [ZyNOS](https://en.wikipedia.org/wiki/ZyNOS).

# Before

```
XMG1915# configure
  %Invalid command "configure"
XMG1915# 
boot               cable-diagnostics  clear              disable           
erase              exit               igmp-flush         import            
logout             mac-flush          no                 ping              
ping6              release            reload             renew             
reset              restart            show               test              
traceroute         traceroute6        
```

# After

```
XMG1915# 
baudrate           boot               cable-diagnostics  clear             
configure          copy               disable            enable            
erase              ethernet           exit               help              
history            igmp-flush         import             kick              
logout             mac-flush          no                 ping              
ping6              release            reload             renew             
reset              restart            show               ssh               
test               traceroute         traceroute6        write             

XMG1915# configure 
XMG1915(config)# 
aaa                       admin-password            arp                      
bandwidth-control         client                    cloud                    
cluster                   copy                      dhcp                     
diffserv                  display                   errdisable               
ethernet                  exit                      green-ethernet           
hardware-monitor          help                      history                  
hostname                  https                     igmp-snooping            
interface                 ip                        ipv6                     
lacp                      lldp                      logins                   
logout                    loopguard                 mac-aging-time           
mac-based-vlan            mac-filter                mac-forward              
mac-transfer              mirror-port               mstp                     
multi-login               multicast-forward         no                       
password                  port-security             pwr                      
queue                     radius-accounting         radius-server            
remote-management         rmon                      router                   
service-control           snmp-server               spanning-tree            
ssh                       storm-control             syslog                   
tech-support              time                      time-range               
timesync                  transceiver-info          trunk                    
vendor-id-based-vlan      vlan                      vlan-type                
voice-vlan                
```

# Usage notes
- The **enable** password is `1234`, yet enable does nothing as we are already on the highest privilege-level by default
- Persist changes using `write memory`

# Raw memory address/reproduction
- No code signing of any kind involved, just LZMA and checksums
- Work done ad hoc with the help of multiple LLM with multiple levels of refusal
- TLDR: `0x802ccfd0` needs to return 1. repack losely based on OpenWrt [firmware-utils](https://git.openwrt.org/project/firmware-utils/)
- I will publish the full script after clean-up in case of any interest (Stars, Issues)

# See also
- https://openwrt.org/inbox/toh/zyxel/xmg1915-18ep
