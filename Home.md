> Welcome to the mbed-cloud-client-example wiki!

When use Wizfi310 shield with Nucleo board with then, have to be set as shown below<br />
![Target board](https://github.com/DanielDmlee/mbed-cloud-client-example/blob/Add_Wizfi310/Nucleo_Wifi310_SDcard.jpg)
![SD card stting](https://github.com/DanielDmlee/mbed-cloud-client-example/blob/Add_Wizfi310/SD_Card_Configure2.jpg)
<br />
mbed-cloud-client-example/<br />
Json open for SD setting<br />
 mbed-cloud-client-example/storage-selector/sd-driver/config/mbed_lib.json

<code>       "NUCLEO_F429ZI": {</code><br />
Modify from <br />
<code>-             "SPI_MOSI": "PC_12",</code><br />
<code>-             "SPI_MISO": "PC_11",</code><br />
<code>-             "SPI_CLK":  "PC_10",</code><br />
<code>-             "SPI_CS":   "PA_15"</code><br />
Modify to <br />
<code>+             "SPI_MOSI": "PA_7",</code><br />
<code>+             "SPI_MISO": "PA_6",</code><br />
<code>+             "SPI_CLK":  "PA_5",</code><br />
<code>+             "SPI_CS":   "PD_14"</code><br />
<code>        },</code><br />
