## IP2Location Class
<dl>
  <dt>class IP2Location(database_file_path, file_mode)</dt>
  <dd>Initiate the IP2Location class and load the IP2Location BIN database.</dd>
  <dd>
    <dl>
        <dt>Parameters:</dt>
        <dd>database_file_path (str) – (Required) The file path links to IP2Location BIN databases.</dd>
        <dd>file_mode (str) – (Optional) The file mode used to open the IP2Location BIN database. Default is File I/O.</dd>
    </dl>
  </dd>
</dl>

<dl>
  <dt>get_all (ip_address)</dt>
  <dd>Retrieve geolocation information for an IP address.</dd>
  <dd>
    <dl>
        <dt>Parameters:</dt>
        <dd>ip_address (str) – (Required) The IP address (IPv4 or IPv6).</dd>
    </dl>
  </dd>
  <dd>
    <dl>
        <dt>Returns:</dt>
        <dd>Returns the geolocation information in dict. Refer below table for the fields avaliable in the dict.</dd>
    </dl>
  </dd>
  <dd>
    <dl>
        <dt>Returns type:</dt>
        <dd>dict.</dd>
    </dl>
  </dd>
  <dd>
    <dl>
        <dt>RETURN FIELDS</dt>
        <dd>
<table class="docutils align-default">
<thead>
<tr class="row-odd"><th class="head"><p>Field Name</p></th>
<th class="head"><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="row-even"><td><p>country_short</p></td>
<td><p>Two-character country code based on ISO 3166.</p></td>
</tr>
<tr class="row-odd"><td><p>country_long</p></td>
<td><p>Country name based on ISO 3166.</p></td>
</tr>
<tr class="row-even"><td><p>region</p></td>
<td><p>Region or state name.</p></td>
</tr>
<tr class="row-odd"><td><p>city</p></td>
<td><p>City name.</p></td>
</tr>
<tr class="row-even"><td><p>isp</p></td>
<td><p>Internet Service Provider or company’s name.</p></td>
</tr>
<tr class="row-odd"><td><p>latitude</p></td>
<td><p>City latitude. Defaults to capital city latitude if city is unknown.</p></td>
</tr>
<tr class="row-even"><td><p>longitude</p></td>
<td><p>City longitude. Defaults to capital city longitude if city is unknown.</p></td>
</tr>
<tr class="row-odd"><td><p>domain</p></td>
<td><p>Internet domain name associated with IP address range.</p></td>
</tr>
<tr class="row-even"><td><p>zipcode</p></td>
<td><p>ZIP code or Postal code. <a class="reference external" href="https://www.ip2location.com/zip-code-coverage">172 countries supported</a>.</p></td>
</tr>
<tr class="row-odd"><td><p>timezone</p></td>
<td><p>UTC time zone (with DST supported).</p></td>
</tr>
<tr class="row-even"><td><p>netspeed</p></td>
<td><p>Internet connection type.</p></td>
</tr>
<tr class="row-odd"><td><p>idd_code</p></td>
<td><p>The IDD prefix to call the city from another country.</p></td>
</tr>
<tr class="row-even"><td><p>area_code</p></td>
<td><p>A varying length number assigned to geographic areas for calls between cities. <a class="reference external" href="https://www.ip2location.com/area-code-coverage">223 countries supported</a>.</p></td>
</tr>
<tr class="row-odd"><td><p>weather_code</p></td>
<td><p>The special code to identify the nearest weather observation station.</p></td>
</tr>
<tr class="row-even"><td><p>weather_name</p></td>
<td><p>The name of the nearest weather observation station.</p></td>
</tr>
<tr class="row-odd"><td><p>mcc</p></td>
<td><p>Mobile Country Codes (MCC) as defined in ITU E.212 for use in identifying mobile stations in wireless telephone networks, particularly GSM and UMTS networks.</p></td>
</tr>
<tr class="row-even"><td><p>mnc</p></td>
<td><p>Mobile Network Code (MNC) is used in combination with a Mobile Country Code(MCC) to uniquely identify a mobile phone operator or carrier.</p></td>
</tr>
<tr class="row-odd"><td><p>mobile_brand</p></td>
<td><p>Commercial brand associated with the mobile carrier. You may click <a class="reference external" href="https://www.ip2location.com/mobile-carrier-coverage">mobile carrier coverage</a> to view the coverage report.</p></td>
</tr>
<tr class="row-even"><td><p>elevation</p></td>
<td><p>Average height of city above sea level in meters (m).</p></td>
</tr>
<tr class="row-odd"><td><p>usage_type</p></td>
<td><p>Usage type classification of ISP or company.</p></td>
</tr>
<tr class="row-even"><td><p>address_type</p></td>
<td><p>IP address types as defined in Internet Protocol version 4 (IPv4) and Internet Protocol version 6 (IPv6).</p></td>
</tr>
<tr class="row-odd"><td><p>category</p></td>
<td><p>The domain category based on <a class="reference external" href="https://www.ip2location.com/free/iab-categories">IAB Tech Lab Content Taxonomy</a>.</p></td>
</tr>
<tr class="row-even"><td><p>district</p></td>
<td><p>District or county name.</p></td>
</tr>
<tr class="row-odd"><td><p>asn</p></td>
<td><p>Autonomous system number (ASN). BIN databases.</p></td>
</tr>
<tr class="row-even"><td><p>as_name</p></td>
<td><p>Autonomous system (AS) name.</p></td>
</tr>
</tbody>
</table>
        </dd>
    </dl>
  </dd>
</dl>
