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
</dl>
