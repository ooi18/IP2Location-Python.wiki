## IP2Location Class
**_class IP2Location(database_file_path, file_mode)_**

  Initiate the IP2Location class and load the IP2Location BIN database.

  **_Parameters:_**

    database_file_path (str) – (Required) The file path links to IP2Location BIN databases.

    file_mode (str) – (Optional) The file mode used to open the IP2Location BIN database. Default is File I/O.

**_get_all (ip_address)_**

  Retrieve geolocation information for an IP address.

  _**Parameters:**_

      ip_address (str) – (Required) The IP address (IPv4 or IPv6).

  _**Returns:**_

      Returns the geolocation information in dict. Refer below table for the fields avaliable in the dict.

  **_Returns type:_**

      dict.

  **_RETURN FIELDS_**

| Field Name       | Description                                                  |
| ---------------- | ------------------------------------------------------------ |
| country_code     | Two-character country code based on ISO 3166.                |
| country_alpha3_code | Three-character country code based on ISO 3166.           |
| country_numeric_code | Three-character country code based on ISO 3166.          |
| capital          | Capital of the country.                                      |
| country_demonym  | Demonym of the country.                                      |
| total_area       | Total area in km{sup}`2`.                                    |
| population       | Population of year 2014.                                     |
| idd_code         | The IDD prefix to call the city from another country.        |
| currency_code    | Currency code based on ISO 4217.                             |
| currency_name    | Currency name.                                               |
| currency_symbol  | Currency symbol.                                             |
| lang_code        | Language code based on ISO 639.                              |
| lang_name        | Language name.                                               |
| cctld            | Country-Code Top-Level Domain.                               |

