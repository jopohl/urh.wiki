**Device**  | Capabilities | **Native support** | **External backend support**
------------|--------------|--------------------|-----------------------------
HackRF      | RX/TX        | :white_check_mark: | :white_check_mark: (Gnuradio)
RTLSDR      | RX           | :white_check_mark: | :white_check_mark: (Gnuradio)
RTLSDR (TCP)| RX           | :white_check_mark: | :x:
DX Patrol (RTLSDR) | RX           | :white_check_mark:       | :white_check_mark: (Gnuradio)
USRP N-series      | RX/TX        | :white_check_mark:       | :white_check_mark: (Gnuradio)
USRP B/X-series    | RX/TX        | :white_check_mark:       | :white_check_mark: (Gnuradio)
BladeRF     | RX/TX        | :x:                 | :white_check_mark: (Gnuradio)
FUNcube     | RX           | :x:                 | :white_check_mark: (Gnuradio)
SDRPlay     | RX           | :white_check_mark:               | :white_check_mark: (Gnuradio)
AirSpy R2   | RX           | :white_check_mark:     | :white_check_mark: (Gnuradio)
AirSpy Mini | RX           | :white_check_mark:     | :white_check_mark: (Gnuradio)
LimeSDR     | RX/TX        | :white_check_mark:     | :x:
YARD Stick One | RX/TX     | :x: | :white_check_mark: (RfCat, only TX)

_RX = SDR is able to receive, TX = SDR is able to transmit_

Native device support is provided by C extensions and normally URH finds automatically all your installed SDR libraries and creates the corresponding native device extension. However, you can enforce enabling or disabling native extensions with the following flags:

| Device Extension        | Force enable           | Force disable  |
| ------------- |-------------| -----|
| AirSpy     | ``` --with-airspy ```| ``` --without-airspy ``` |
| HackRF     | ``` --with-hackrf ```| ``` --without-hackrf ``` |
| LimeSDR     | ``` --with-limesdr ```| ``` --without-limesdr ``` |
| RTL-SDR     | ``` --with-rtlsdr ```| ``` --without-rtlsdr ``` |
| SDRplay    | ``` --with-sdrplay ```| ``` --without-sdrplay ``` |
| USRP     | ``` --with-usrp ```| ``` --without-usrp ``` |

For example, ``` python setup.py --with-hackrf --without-limesdr install```, will enforce installation with HackRF extension, but disable LimeSDR extension in any case. Other device extensions will be enabled if the corresponding library is found, as is the default for a device, when no flag is given.

Note, you do not have to reinstall URH if you installed a new device library afterwards. You can rebuild native device extensions in GUI via __Options__ -> __Device__.