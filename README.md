# automacao-nat-pfsense
```
import ipaddress

source_base = ipaddress.ip_network("100.64.0.0/22")
public_base = ipaddress.ip_address("131.161.119.32")

source_blocks = list(source_base.subnets(new_prefix=28))

for i, block in enumerate(source_blocks):
    public_ip = public_base + i
    print(f"""<rule>
  <interface>SAIDA</interface>
  <source>
    <network>{block}</network>
  </source>
  <destination>
    <any/>
  </destination>
  <target>{public_ip}</target>
  <descr>NAT {block} → {public_ip}</descr>
</rule>""")
