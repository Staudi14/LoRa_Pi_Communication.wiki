<- [Back to home](https://github.com/Staudi14/LoRa_Pi_Communication/wiki/)
# Preample
The libryry uses the BCM Numbering. The pin numbers can be seen in following diagramm.

<img style="float: left;" src="https://github.com/Staudi14/LoRa_Pi_Communication/blob/master/Raspberry%20Pi%20Pinout.PNG">

Image taken from: [de.pinout.xyz](https://de.pinout.xyz/#)

## Default Pinning
<table>
    <tr>
        <th><b>Pin on LoRa module</b></th>
        <th><b>Pin on Raspberry Pi (BCM Numbering)</b></th>
    </tr>
    <tr>
        <th>NSS (SS)</th>
        <th>22</th>
    </tr>
    <tr>
        <th>Reset</th>
        <th>27</th>
    </tr>
    <tr>
        <th>DIO0</th>
        <th>17</th>
    </tr>
    <tr>
        <th>MOSI</th>
        <th>10</th>
    </tr>
    <tr>
        <th>MISO</th>
        <th>9</th>
    </tr>
    <tr>
        <th>SCLK (SCK)</th>
        <th>11</th>
    </tr>
</table>

# Function description

## Setting up SPI communication

### setSPIPort(port)
Sets the used SPI port. Newer Raspberry Pi's (Raspberry Pi 2 and above) have two SPI interfaces.
Must be called before [begin()](https://github.com/Staudi14/LoRa_Pi_Communication/wiki/Documentation-LoRaClass#begin)!!
<table>
    <tr>
        <th></th>
        <th><b>Parameter</b></th>
        <th><b>MISO - Pin</b></th>
        <th><b>MOSI - Pin</b></th>
        <th><b>SCK - Pin</b></th>
    </tr>
    <tr>
        <th>SPI0 (default)</th>
        <th>0</th>
        <th><b>9</b></th>
        <th><b>10</b></th>
        <th><b>11</b></th>
    </tr>
    <tr>
        <th>SPI1</th>
        <th>1</th>
        <th><b>19</b></th>
        <th><b>20</b></th>
        <th><b>21</b></th>
    </tr>
</table>

### setSPIFrequency(frequency)
Must be called befor begin!!!! This methode is used to manually set the SPI frequency. If a logic level converter is used then it is sometimes necessery to adjust the SPI frequency since the logic level converter often can't handle higher frequencies.

## Setting up the Module

### begin()
Must be called at the beginning of the programm. If you want to change the used Pins call [setPins](https://github.com/Staudi14/LoRa_Pi_Communication/wiki/Documentation-LoRaClass#setpinsss-reset-dio0) before calling the begin methode.

### setPins(ss, reset, dio0)
Changes the used Pins.

### setFrequency(frequency)
Sets send and receive frequency. Possible parameters are:
<table>
    <tr>
        <th><b>Parameter</b></th>
        <th><b>Frequency</b></th>
    </tr>
    <tr>
        <th>433e6</th>
        <th>433MHz</th>
    </tr>
    <tr>
        <th>868e6</th>
        <th>868MHz (set per default)</th>
    </tr>
    <tr>
        <th>915e6</th>
        <th>915MHz</th>
    </tr>
</table>

### setTxPower(level, ouputPin)
The outputPin Parameter is an optional Parameter and spezifies the output power boost pin whichs default pin is BCM 5. The default output power is 17dBm. For possible output power please consult the datasheet of your used chip.

### setSpreadingFactor(sf)
Sets the spreading factor of the module. If you want to know how the spreading factor is determined please consult the datasheet of the used chip.

### setSignalBandwidth(sbw)
Sets the bandwidth of the module. If you want to know how the bandwidth is determined please consult the datasheet of the used chip.

### setCodingRade4(denominator)
Sets the coding rate of the module. If you want to know how the coding rate is determined please consult the datasheet of the used chip.

### setPreambleLength(length)
Sets the preamble length of the module. If you want to know how the preamble length is determined please consult the datasheet of the used chip.

### setSyncWord(sw)
Sets teh sync word  of the module. If you want to know how the sync word is determined please consult the datasheet of the used chip.

### enableCrc()
Enables the cyclic redundancy check. For more infos consult the datasheet of the used chip.

### disableCrc()
Disables the cyclic redundyncy check. For more infos consult the datasheet of the used chip.

### enableInvertIQ()
Is needed for sending and receiving LoRa messages should only be used if you know exactly what you are doing.

### disableInvertIQ()
Same as above.

### setOCP()
Sets the overcurrent protection level (per default 100mA)

## Sending Data
Documentation is work in Progress

## Receiving Data
Documentation is work in Progress