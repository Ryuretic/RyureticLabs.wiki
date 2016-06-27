# Configuring Ryuretic_Intf.py

Configuring the Ryuretic_Intf.py file is a straight forward process. In #4, the programmer simply chooses the layer for which a rule is to be implemented. Ryuretic takes care of forwarding packets to the appropriate handler. Currently, the Ryuretic platform provides specific handlers for Ethernet (_handle_eth_), ARP (_handle_arp_), IP (handle_ip), ICMP (_handle_icmp_), TCP (_handle_tcp_) and udp(_handle_udp_). All other packet types are forwarded to the handler for undefined packets (handle_unk). In the future, Ryuretic will also include handlers for IPv6, DHCP, and a few others. Below is an example of one handler.  

```
#[4] Use below handles to direct packets to modules...
def handle eth(self,pkt):
    fields, ops = self.default Field Ops(pkt)
    self.switch_mod(pkt,fields,ops)
```

Additionally, every handler must receive a pkt object and then assign values to the **_fields_** and **_ops_** hashes before calling the switch_mod method to pass these values to Ryuretic's backend. Failure to pass at least the default **_fields_** and **_ops_** values to the _switch_mod()_ method will cause the controller to malfunction. However, the programmer is free to develop their own code for returning appropriate **_fields_** and **_ops_** hashes. This is done in #[5] of the Ryuretic_Intf file. 

When creating a definition in the Ryuretic_Intf file, programmer must accept the packet (pkt). To see what values are contained in the pkt, the programmer can issue a print statement in their method or in the handler where they intend to call the method from (e.g., _handle_tcp(self,pkt)_). Currently the fields available to Ryuretic are: 

<table>
<tr>
<td>srcmac</td><td>dstmac</td><td>ethtype</td><td>srcip</td><td>dstip</td><td>hlen</td><td>plen</td><td>opcode</td>
</tr>
<tr>
<td>proto</td><td>hwtype</td><td>ttl</td><td>id</td><td>ver</td><td>flags</td><td>offset</td><td>opt</td>
</tr>
<tr>
<td>tos</td><td>csum</td><td>code</td><td>data</td><td>ack</td><td>dstport</td><td>option</td><td>seq</td>
</tr>
<tr>
<td>srcport</td><td>urgent</td><td>winsize</td><td>bits</td><td>t_lenth</td>
</tr>
</table> 

To work with a specific field, the programmer accesses the value using one of the above keys. For example:

`pkt['srcmac'] #returns the MAC address of the packet's source `

These keys are further defined in Pkt_Parse13.py. 

The *_fields_* object is used to communicate to the controller which packet header **_fields_** it is to perform matches on. For the **_fields_** object, note that much of the data from the packet is ported over to **_fields_** as shown in default_Fields: 

```
    def default_Field_Ops(self,pkt):
        def _loadFields(pkt):
            #keys specifies match fields for action. Default is
            #inport and #srcmac. ptype icmp, udp, etc.
            print "loading fields"
            fields = {'keys':['inport','srcmac'],'ptype':[], 
                      'dp':pkt['dp'], 'ofproto':pkt['ofproto'], 
                      'msg':pkt['msg'], 'inport':pkt['inport'], 
                      'srcmac':pkt['srcmac'], 'ethtype':None, 
                      'dstmac':None, 'srcip':None, 'proto':None, 
                      'dstip':None, 'srcport':None, 'dstport':None,
                      'com':None, 'id':0}
            return fields
```
Most of this information is needed to ensure that Ryuretic sends data for the correct switch and packet. However, the programmer specifies in this dictionary which keys are of interest. For instance, if the programmer wants to target a specific input port, then fields is updated as follows: 
```
fields['keys'] = ['inport']
```
If multiple fields are targeted, then fields is updated as follows: 
```
fields['keys'] = ['srcmac', 'dstip']
```
Once the user chooses the fields to match, the operation to occur must be defined. This is done with the **_ops_** object. It too has a default setting received from default_Field_Ops(self,pkt). Observe that the default setting for ops is set as follows in Ryuretic_Intf.py: 

```ops = {'hard_t':None, 'idle_t':None, 'priority':0, 'op':'fwd', 'newport':None}```

In the above example, no hard timeout or idle timeout is specified. Priority is set to 0, and the operation is set to forward. This causes the packet to be forwarded normally. Forwarding is handled by the switch_mod13.py module imported with this library. The newport key is only used when a packet is redirected (redir) or mirrored (mir). The paper, "Ryuretic: A Modular Programming Language for Ryuretic", goes into greater detail of the operations provided by this framework. Currently, Ryuretic supports forwarding (fwd), dropping (drop), redirecting (redir), mirroring (mir) and crafting (craft) packets. 

So, putting this all together, a simple method can be created in Ryuretic to deny specific hosts access to specific IP addresses. 

```
    def Simple_FW(self,pkt):
        fields, ops = self.default_Field_Ops(pkt)
        #blocking w3cschools and facebook
        if pkt['dstip'] in ['141.8.225.80', '173.252.120.68']:
            print "W3Cschools or Facebook is not allowed"
            #tell controller to drop pkts destined for dstip
            fields['keys'],fields['dstip'] = pkt['dstip'], pkt['dstip']
            ops['priority'] = 100
            ops['op']= 'drop'
            ops['idle_t']=60 #leave this rule in the switch for 60 seconds of idle time
        return fields, ops
```