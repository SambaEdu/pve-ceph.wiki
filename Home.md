# conf initiale ilo
 
# installation des dépôts hpe

```
apt install curl
echo "deb http://downloads.linux.hpe.com/SDR/repo/mcp/ stretch/current non-free">/etc/apt/sources.list.d/hpe.list
curl http://downloads.linux.hpe.com/SDR/hpePublicKey2048_key1.pub | apt-key add -
apt update
apt install hponcfg hp-ams
```
récup de la config actuelle de la baie: créer un ficiher xml avec : 
 
```
<RIBCL VERSION="2.23">
<LOGIN USER_LOGIN="administrator" PASSWORD="password">
<HARD_DRIVE_ZONE MODE="read">
<READ_ZONE_TABLE/>
</HARD_DRIVE_ZONE>
</LOGIN>
</RIBCL>
```
ensuite `hponcfg -f read.xml`

créer un fichier xml de cette forme: 
```
<RIBCL VERSION="2.23">
<LOGIN USER_LOGIN="administrator" PASSWORD="xxxxx">
<HARD_DRIVE_ZONE MODE="write">
<WRITE_ZONE_TABLE>
<TYPE_ID value="1"/>
<SEP_NODE_ID value="4"/>
<HOST_PORT value="1"/>
<BAY value="1"/>
<BAY value="2"/>
<BAY value="3"/>
<BAY value="4"/>
<BAY value="5"/>
<BAY value="6"/>
<BAY value="7"/>
<BAY value="8"/>
<HOST_PORT value="2"/>
<BAY value="9"/>
<BAY value="10"/>
<BAY value="11"/>
<BAY value="12"/>
<BAY value="13"/>
<BAY value="14"/>
<BAY value="15"/>
<BAY value="16"/>
<HOST_PORT value="3"/>
<BAY value="17"/>
<BAY value="18"/>
<BAY value="19"/>
<BAY value="20"/>
<BAY value="21"/>
<BAY value="22"/>
<BAY value="23"/>
<BAY value="24"/>
<HOST_PORT value="4"/>
<HOST_PORT value="UNASSIGNED"/>
</WRITE_ZONE_TABLE>
</HARD_DRIVE_ZONE>
</LOGIN>
</RIBCL>

```
