# Spectrogram View
_New in Version 1.8_

With the spectrogram you can view the frequency spectrum of your signal during time. Simply use this feature via ``` Signal View -> Spectrogram ``` as shown below.

![Spectrogram](https://github.com/jopohl/urh/blob/master/data/screenshots/spectrogram.png)

## Configuration
The spectrogram view has three parameters:
1. __FFT Window Size__ is the used STFT (Short-Time-Fourier-Transform) window size and determines the time resolution of the spectrogram.
2. __Data<sub>min</sub>__ is the minimal frequency magnitude for the spectrogram. All magnitudes below __Data<sub>min</sub>__ will be set to this value. 
3. __Data<sub>max</sub>__ is the maximal frequency magnitude for the spectrogramm. All magnitudes above __Data<sub>max</sub>__ will be set to this value. 

You can change the appearance of the spectrogram by changing the colormap using ``` Edit -> Options -> View ```.

## Separating Channels  
With the spectrogram view you can also apply a bandpass filter to a defined selection and seperate channels from each other or correct misaligned signals. To do this, make a selection around your desired frequency band like this:

![Spectrogram Channels](https://github.com/jopohl/urh/blob/master/data/screenshots/spectrogram_channels.png)

then _right click_ on the spectrogram and select ``` Create signal from frequency selection ```. A filtered signal will be created and added under the original signal. If you are not pleased with the result, try tuning the filter bandwidth using context menu and click ``` Configure filter bandwidth... ``` to make the following dialog appear:

![Spectrogram Filter Bandwidth](https://github.com/jopohl/urh/blob/master/data/screenshots/spectrogram_filter_bandwidth.png)

Here you can e.g. increase accuracy of the filter by choosing a lower bandwidth.