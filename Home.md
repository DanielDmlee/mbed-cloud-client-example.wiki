> Welcome to the mbed-cloud-client-example wiki!

This branch included the Wizfi310 shield board.
Complete test with NUCLEO_F429ZI board.

For SD setting<br />
mbed-cloud-client-example/storage-selector/sd-driver/config/mbed_lib.json

<code>       "NUCLEO_F429ZI": {</code><br />
<code>-             "SPI_MOSI": "PC_12",</code><br />
<code>-             "SPI_MISO": "PC_11",</code><br />
<code>-             "SPI_CLK":  "PC_10",</code><br />
<code>-             "SPI_CS":   "PA_15"</code><br />
<code>+             "SPI_MOSI": "PA_7",</code><br />
<code>+             "SPI_MISO": "PA_6",</code><br />
<code>+             "SPI_CLK":  "PA_5",</code><br />
<code>+             "SPI_CS":   "PD_14"</code><br />
<code>        },</code><br />
