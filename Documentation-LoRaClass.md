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
        <th>868MHz</th>
    </tr>
    <tr>
        <th>915e6</th>
        <th>915MHz</th>
    </tr>
</table>

## setTxPower(level, ouputPin)
The outputPin Parameter is an optional Parameter and spezifies the output power boost pin whichs default pin is BCM 5. The default output power is 17dBm. For possible output power please consult the datasheet of your used chip.