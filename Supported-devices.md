**Device**  | Capabilities | **Native support** | **External backend support**
------------|--------------|--------------------|-----------------------------
AirSpy Mini | RX           | :heavy_check_mark:     | :heavy_check_mark: (Gnuradio)
AirSpy R2   | RX           | :heavy_check_mark:     | :heavy_check_mark: (Gnuradio)
BladeRF     | RX/TX        | :heavy_check_mark:                 | :heavy_check_mark: (Gnuradio)
DX Patrol (RTLSDR) | RX           | :heavy_check_mark:       | :heavy_check_mark: (Gnuradio)
FUNcube     | RX           | :x:                 | :heavy_check_mark: (Gnuradio)
HackRF      | RX/TX        | :heavy_check_mark: | :heavy_check_mark: (Gnuradio)
rad1o       | RX/TX        | :heavy_check_mark: | :heavy_check_mark: (Gnuradio)
LimeSDR     | RX/TX        | :heavy_check_mark:     | :x:
PlutoSDR      | RX/TX        | :heavy_check_mark: | :x:
RTLSDR      | RX           | :heavy_check_mark: | :heavy_check_mark: (Gnuradio)
RTLSDR (TCP)| RX           | :heavy_check_mark: | :x:
SDRPlay     | RX           | :heavy_check_mark: (__only__ v2.13 API)              | :heavy_check_mark: (Gnuradio)
USRP N-series      | RX/TX        | :heavy_check_mark:       | :heavy_check_mark: (Gnuradio)
USRP B/X-series    | RX/TX        | :heavy_check_mark:       | :heavy_check_mark: (Gnuradio)
YARD Stick One | RX/TX     | :x: | :heavy_check_mark: (RfCat, only TX)
Flipper Zero | RX/TX       | :x: | :heavy_check_mark: (.sub files, TX limited (Generator))

_RX = SDR is able to receive, TX = SDR is able to transmit_

Native device support is provided by C extensions and normally URH finds automatically all your installed SDR libraries and creates the corresponding native device extension. You can, however, enforce enabling or disabling native extensions with the following flags:

| Device Extension        | Force enable           | Force disable  |
| ------------- |-------------| -----|
| AirSpy     | ``` --with-airspy ```| ``` --without-airspy ``` |
| BladeRF     | ``` --with-bladerf ```| ``` --without-bladerf ``` |
| HackRF     | ``` --with-hackrf ```| ``` --without-hackrf ``` |
| LimeSDR     | ``` --with-limesdr ```| ``` --without-limesdr ``` |
| PlutoSDR | ``` --with-plutosdr ```| ``` --without-plutosdr ``` |
| RTL-SDR     | ``` --with-rtlsdr ```| ``` --without-rtlsdr ``` |
| SDRplay    | ``` --with-sdrplay ```| ``` --without-sdrplay ``` |
| USRP     | ``` --with-usrp ```| ``` --without-usrp ``` |

For example, ``` python setup.py --with-hackrf --without-limesdr install```, will enforce installation with HackRF extension, but disable LimeSDR extension in any case. Other device extensions will be enabled if the corresponding library is found, as is the default for a device, when no flag is given.

Note, you do not have to reinstall URH if you installed a new device library afterwards. You can rebuild native device extensions in GUI via __Options__ -> __Device__.